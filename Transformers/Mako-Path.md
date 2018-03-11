## Description

This transformer is invoked on any asset which includes `mako-path` in its pipeline. It will render the value of a metadata property named 'path' if one exists, and set the rendered value as the `path` attribute of the asset itself. All items from the project level configuration will be provided to the template context.