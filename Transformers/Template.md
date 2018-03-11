## Description

This transformer is invoked on any asset which includes `template` in its pipeline. It will create a [python template string](https://docs.python.org/3.4/library/string.html#template-strings) from the asset data, pasing the following keyword arguments to `substitute()`:

- `asset_path`: The path value of the asset being transformed
- `**`: The asset metadata will be merged into the project level configuration
 (project level config taking precedence) and the resulting map will be unpacked
 and passed as keyword arguments