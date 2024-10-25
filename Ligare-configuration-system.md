`Ligare.programming` supports a "pluggable," type safe system for loading TOML files into Python objects.

# Getting Started

The config system has four major components to be aware of:

* `AbstractConfig` implementations
* Pydantic integration
* The config builder class `ConfigBuilder(Generic[TConfig])`
* The `load_config(...)` method

## `AbstractConfig` implementations and Pydantic

The `AbstractConfig` abstract class is the base class used to refer to "pluggable" config types. All pluggable config types inherit `AbstractConfig`, and are used in `ConfigBuilder(Generic[TConfig])` to create a new type from a set of these types.

Config types also inherit the `BaseModel` type from Pydantic to gain type safety. This ensures that any names, types, and values used to hydrate a config type will not contain incorrect data types.

An example config type might look something like this.

```python
class Config(BaseModel, AbstractConfig):
    a_value: str
    logging: LoggingConfig = LoggingConfig()

    # more on post_load later ...
    @override
    def post_load(self) -> None:
        return super().post_load()
```

Make note that a config type can contain members whose types are also config types, such as `LoggingConfig`, which looks like this.

```python
class LoggingConfig(BaseModel):
    log_level: str = "INFO"
```

## `ConfigBuilder(Generic[TConfig])`

`ConfigBuilder(Generic[TConfig])` is a [builder class](https://en.wikipedia.org/wiki/Builder_pattern).

The examples above are just Pydantic classes and they can be used as such. The true configuration system lies in how `ConfigBuilder(Generic[TConfig])` takes one or more pluggable config types and creates a single new type with the same type safe semantics.

There are three methods available to add config types to the builder:

* `with_root_config(type[TConfig])`
* `with_configs(list[type[AbstractConfig]] | None)`
* `with_config(type[AbstractConfig])`

The `build()` method returns a new `type[TConfig]`, where the final type contains _all_ of the `AbstractConfig` types configured with the builder. It operates thusly:

1. If only a root config type is supplied, the returned type is the same root config type.
2. If no config types are supplied, or if any config type has an invalid name, the builder stops.
3. If a root config is not supplied, the first config supplied becomes the root config.
4. The root config type gains an attribute for every other config supplied, whose name is the lower-cased type name, without the trailing "class".

Using the earlier examples, these usages will all return the same value:

```python
config_type = ConfigBuilder[Config]()\
    .with_root_config(Config)\
    .with_config(LoggingConfig)\
    .build()

# .with_config(LoggingConfig) isn't needed because Config already contains this attribute
config_type = ConfigBuilder[Config]()\
    .with_root_config(Config)\
    .build()
```

And when involving an additional config type:

```python
class DatabaseConfig(BaseModel):
    connection_str: str

config_type = ConfigBuilder[Config]()\
    .with_root_config(Config)\
    .with_config(DatabaseConfig)\
    .build()

# just [DatabaseConfig] works too
config_type = ConfigBuilder[Config]()\
    .with_root_config(Config)\
    .with_configs([LoggingConfig, DatabaseConfig])\
    .build()

config_type = ConfigBuilder[Config]()\
    .with_config(Config)
    .with_config(DatabaseConfig)\
    .build()

config_type = ConfigBuilder[Config]()\
    .with_configs([Config, DatabaseConfig])\
    .build()
```

## `load_config(type[TConfig], str | Path, AnyDict | None = None)`

`load_config(...)` can be used with any Pydantic type, including the generated type from `ConfigBuilder(Generic[TConfig])`. It takes in the type and a path to a TOML file, and optionally any values that should override values contained in the TOML file.

`load_config(...)` is also responsible for calling `post_load()` on the config type it is given, which it does immediately after instantiating and hydrating the type.

If we consider an example like:

```python
config_type = ConfigBuilder[Config]()\
    .with_configs([Config, DatabaseConfig])\
    .build()
```

we know `config_type` is analogous, though not identical, to this class:

```python
class Config:
    a_value: str
    logging: LoggingConfig = LoggingConfig()

    database: DatabaseConfig

    @override
    def post_load(self) -> None:
        return super().post_load()
```

which means that we can expect TOML like this to hydrate the class correctly:

```toml
a_value = "abc123"

[logging]
log_level = "DEBUG"

[database]
connection_str = "sqlite:///:memory:
```

To do this, `load_config(...)` is called as such:

```python
config = load_config(config_type, "/path/to/the/file.toml")
```

These values can then be accessed through the object's attributes:

```python
print(config.a_value) # abc123
print(config.logging.log_level) # DEBUG
print(config.database.connection_str) # sqlite:///:memory:
```
