# Doctrine ORM Support — Design Spec

**Project**: phpstan-rust — A PHPStan clone in Rust
**Sub-project**: 3b/?. Doctrine ORM Support
**Date**: 2026-06-01
**Status**: Draft

## Overview

Build Doctrine ORM type inference and rules as a first-class built-in extension. Doctrine is the most complex ORM for static analysis because entity mappings, association types, repository generics, and query builder chains are all defined dynamically through metadata/annotations/attributes rather than native PHP types.

## Goals

- Resolve entity field types from Doctrine ORM mappings (attributes + annotations)
- Type `EntityManager::find(Entity::class, id)` → `?Entity`
- Type `EntityManager::getRepository(Entity::class)` → `EntityRepository<Entity>`
- Type `Repository::findOneBy(...)` → `?Entity`
- Type `Repository::findBy(...)` → `Entity[]`
- Type `Repository::findAll()` → `Entity[]`
- Type `QueryBuilder::getQuery()->getResult()` → `Entity[]`
- Type `QueryBuilder::getQuery()->getOneOrNullResult()` → `?Entity`
- Type `QueryBuilder::getQuery()->getSingleResult()` → `Entity`
- Resolve association types: `OneToOne`, `OneToMany`, `ManyToOne`, `ManyToMany`
- Support `Collection<int, Entity>` for `OneToMany`/`ManyToMany` inversed side
- Support embedded classes
- Honour `objectManagerLoader` config to bootstrap entity metadata
- Gracefully degrade when metadata can't be loaded (fall back to `mixed`/`object`)
- Built-in rule: detect accessing undefined entity fields

## Non-Goals

- Support for `doctrine/mongodb-odm` (separate extension)
- Support for Doctrine 2 annotation format (attributes only in v1)
- Runtime Doctrine connection (only static metadata parsing)

## Approach

Doctrine support lives in `phpstan-doctrine` crate within the workspace. It registers:

1. **DynamicReturnTypeExtensions** for EntityManager, Repository, QueryBuilder, EntityRepository, Collection
2. **ClassReflector extension** to resolve entity field types from metadata
3. **Rule** to detect undefined entity field access
4. **ConfigProvider** for `parameters.doctrine` config section

## Architecture

```
phpstan-doctrine/
├── Cargo.toml
└── src/
    ├── lib.rs                   # Plugin entry point + registration
    ├── metadata/
    │   ├── mod.rs
    │   ├── loader.rs            # Load metadata from PHP files (via parser)
    │   ├── entity.rs            # Entity metadata: fields, associations, embeds
    │   └── type_map.rs          # DBAL types → PHP types mapping table
    ├── reflection/
    │   ├── mod.rs
    │   ├── entity_reflector.rs  # Override class types for entities
    │   └── repository_reflector.rs  # Generic repository resolution
    └── extensions/
        ├── mod.rs
        ├── entity_manager.rs    # EM find, persist, flush, getRepository
        ├── repository.rs        # GenericRepository typed methods
        ├── query_builder.rs     # QueryBuilder → Query → Result
        └── collection.rs        # Collection<Key, T> array access
```

## Metadata Resolution

The critical challenge: Doctrine ORM metadata lives in PHP attributes, not in types. phpstan-rust needs to parse entity PHP files to extract this metadata without running PHP code.

### Phase 1: Parse Entity PHP Files

The `php-parser` crate (spec 1) parses entity PHP files. We extract:

```rust
pub struct EntityMetadata {
    pub class_name: String,
    pub table_name: Option<String>,
    pub fields: Vec<FieldMapping>,
    pub associations: Vec<AssociationMapping>,
    pub embeds: Vec<EmbedMapping>,
    pub lifecycle_callbacks: Vec<LifecycleCallback>,
    pub repository_class: Option<String>,
}

pub struct FieldMapping {
    pub property: String,
    pub column_name: String,
    pub dbal_type: DbalType,                   // string, integer, boolean, etc.
    pub php_type: PhpType,                     // resolved PHP type
    pub nullable: bool,
    pub enum_type: Option<String>,             // backed enum class
    pub generated: Option<GeneratedValue>,     // AUTO, SEQUENCE, UUID, etc.
}

pub enum DbalType {
    Integer, BigInt, SmallInt,
    String, Text, Guid,
    Boolean,
    Decimal, Float,
    DateTime, DateTimeImmutable, Date, Time,
    Json, Array, SimpleArray,
    Object,
    Custom(String),
}
```

### Phase 2: DBAL Type → PHP Type Mapping

```rust
fn dbal_to_php_type(dbal: &DbalType, nullable: bool) -> PhpType {
    match dbal {
        DbalType::Integer | DbalType::SmallInt => int,
        DbalType::BigInt => string,          // PHP integers overflow on 64-bit query results
        DbalType::String | DbalType::Text | DbalType::Guid => string,
        DbalType::Boolean => bool,
        DbalType::Decimal | DbalType::Float => float,
        DbalType::DateTime => DateTimeImmutable,
        DbalType::DateTimeImmutable => DateTimeImmutable,
        DbalType::Date => DateTimeImmutable,
        DbalType::Time => DateTimeImmutable,
        DbalType::Json => array,
        DbalType::Array => array,
        DbalType::Object => object,
        DbalType::Custom(_) => mixed,
    }
    // If nullable → union with null
}
```

### Phase 3: Association Resolution

```rust
pub struct AssociationMapping {
    pub property: String,
    pub target_entity: String,
    pub association_type: AssociationType,
    pub inversed_by: Option<String>,
    pub mapped_by: Option<String>,
    pub fetch: FetchMode,
}

pub enum AssociationType {
    OneToOne { owning: bool },
    OneToMany { target_entity: String },
    ManyToOne { target_entity: String },
    ManyToMany { owning: bool, target_entity: String },
}
```

Association type → PHP type mapping:
- `OneToOne` (owning side) → `?TargetEntity`
- `OneToOne` (inversed side) → `?TargetEntity`
- `ManyToOne` → `?TargetEntity`
- `OneToMany` → `Collection<int, TargetEntity>`
- `ManyToMany` → `Collection<int, TargetEntity>`

### Phase 4: Load via ObjectManagerLoader

If `objectManagerLoader` is configured, phpstan-rust parses that PHP bootstrap file to get the entity metadata. The loader file returns a configured `EntityManager`. We statically analyze which entity classes are registered and parse their attributes.

Loading order:
1. Parse `objectManagerLoader` PHP file
2. Extract registered entity class names (from `$config->addEntityPaths()` calls or similar)
3. Parse each entity file with the `php-parser` crate
4. Extract attributes → build `EntityMetadata`

## Dynamic Return Type Extensions

### EntityManager

| Method | Return Type |
|---|---|
| `find(EntityClass, id)` | `?EntityClass` (generic: first arg) |
| `getRepository(EntityClass)` | `EntityRepository<EntityClass>` |
| `persist(entity)` | `void` |
| `flush()` | `void` |
| `remove(entity)` | `void` |
| `clear()` | `void` |
| `getReference(EntityClass, id)` | `EntityClass` |
| `getClassMetadata(EntityClass)` | `ClassMetadata<EntityClass>` |
| `getUnitOfWork()` | `UnitOfWork` |

### EntityRepository

| Method | Return Type |
|---|---|
| `find(id)` | `?T` (T = entity class) |
| `findOneBy(criteria)` | `?T` |
| `findBy(criteria)` | `T[]` |
| `findAll()` | `T[]` |
| `count(criteria)` | `int` |
| `getClassName()` | `class-string<T>` |

### QueryBuilder

| Method | Return Type |
|---|---|
| `getQuery()` | `Query<T>` |
| `select(...)` | `$this` |
| `from(EntityClass, alias)` | `$this` (entity type tracked) |
| `where(...)` → `andWhere(...)` | `$this` |

### Query

| Method | Return Type |
|---|---|
| `getResult()` | `T[]` |
| `getOneOrNullResult()` | `?T` |
| `getSingleResult()` | `T` |
| `toIterable()` | `iterable<T>` |
| `execute()` | `T[]` (or `T` depending on result type) |

### Collection

| Method | Return Type |
|---|---|
| `first()` | `?T` |
| `last()` | `?T` |
| `get(key)` | `?T` |
| `toArray()` | `T[]` |
| `map(callback)` | `array` |
| `filter(callback)` | `Collection<Key, T>` |
| `isEmpty()` | `bool` |
| `contains(element)` | `bool` |
| `indexOf(element)` | `Key\|false` |
| `slice(offset, length)` | `T[]` |
| `count()` | `int` |

## GenericRepository Rule

The user's project has custom generic repositories (`Repositories\GenericRepository<object>`). The rule `RequireQueryBuilderOnRepositoryRule` from symplify enforces that repository methods use QueryBuilder instead of raw DQL. Support this by allowing dynamic generic repository declarations via:

```neon
parameters:
    doctrine:
        repository_types:
            Repositories\GenericRepository: "object"
```

This maps `GenericRepository` to its generic parameter type, so calls to `findBy*` and `findOneBy*` on repositories extending `GenericRepository` resolve correctly.

## Entity Field Access Rule

```rust
pub struct NoUndefinedEntityFieldRule;

impl Rule for NoUndefinedEntityFieldRule {
    fn node_type(&self) -> Vec<NodeKind> { vec![PropertyAccess] }

    fn process(&self, node: &Expr, scope: &Scope, reflector: &dyn ClassReflector) -> Vec<RuleError> {
        // If object is an entity class, check accessed property exists in EntityMetadata
        // If not found, report error: "Property $foo has no defined mapping in Entity"
    }
}
```

## Config

```neon
parameters:
    doctrine:
        objectManagerLoader: .phpstan/phpstan-entitymanager.php
        repository_types:
            Repositories\GenericRepository: "object"
```

```rust
pub struct DoctrineConfig {
    pub object_manager_loader: Option<PathBuf>,
    pub repository_types: HashMap<String, String>,  // class → generic parameter name
}
```

The `ConfigProvider` impl validates that `objectManagerLoader` points to an existing file and `repository_types` keys are valid class names.

## Testing

1. **Metadata parsing**: Entity PHP file with attributes → expected EntityMetadata
2. **Type mapping**: Each DBAL type → correct PhpType
3. **Association mapping**: OneToMany, ManyToOne, etc. → correct Collection/Target type
4. **Extension unit tests**: Mock EntityManager → correct return types per method
5. **Integration tests**: Real entity files → analyzer types fields and associations correctly
6. **GenericRepository test**: Custom repository → findOneBy returns entity type
7. **QueryBuilder chain**: Builder → Query → getResult returns T[]
8. **Undefined field rule**: Entity with undefined property → error
9. **Equivalence tests**: Same entity analyzed by PHPStan and phpstan-rust → same types

## Dependencies

- `phpstan-core` — types, scope, reflection, Rule trait
- `phpstan-plugin` — DynamicReturnTypeExtension, ConfigProvider
- `php-parser` — entity file attribute parsing
- `regex` — attribute extraction from parsed nodes

## Future Work

- Doctrine 2 annotation format (`@ORM\Column`)
- `doctrine/mongodb-odm` support
- `doctrine/orm:2.x` backward compat for entity annotation reading
- Native query result type mapping
- Embedded class field type resolution
- Lifecycle event argument types (`PreFlushEventArgs`, etc.)
- Enum type mapping for backed enums
