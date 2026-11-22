# Autoloading

This library supports two autoloading strategies: Composer's PSR-4 autoloader, and a built-in autoloader for
standalone usage.

## With Composer (Recommended)

When installed via Composer, the library's PSR-4 namespace mapping is registered automatically. Simply require
Composer's autoloader as usual:

```php
<?php

require __DIR__ . '/vendor/autoload.php';
```

No additional configuration is needed — all classes under `DCarbone\PHPFHIRGenerated\` are resolved automatically.

## Without Composer (Standalone)

If you are not using Composer, require the library's built-in autoloader:

```php
<?php

require __DIR__ . '/path/to/src/DCarbone/PHPFHIRGenerated/Autoloader.php';
```

This immediately registers the autoloader via `spl_autoload_register()`.

## How the Built-in Autoloader Works

The
[Autoloader](https://github.com/dcarbone/php-fhir-generated/blob/main/src/DCarbone/PHPFHIRGenerated/Autoloader.php)
class uses a tiered, lazy strategy:

### 1. Core Class Map

Shared (non-version-specific) classes — interfaces, traits, encoding, validation, and client classes — are mapped
in a static class map. When one of these classes is requested, it is loaded directly from the map.

Core classes include:

- `DCarbone\PHPFHIRGenerated\Constants`
- `DCarbone\PHPFHIRGenerated\FHIRVersion`
- `DCarbone\PHPFHIRGenerated\Client\*`
- `DCarbone\PHPFHIRGenerated\Encoding\*`
- `DCarbone\PHPFHIRGenerated\Translation\*`, including the generated `Translation\Maps\HopMap_*` classes
- `DCarbone\PHPFHIRGenerated\Types\*`
- `DCarbone\PHPFHIRGenerated\Validation\*`
- `DCarbone\PHPFHIRGenerated\Versions\VersionConfig`
- `DCarbone\PHPFHIRGenerated\Versions\VersionInterface`
- etc.

### 2. Lazy Version Autoloaders

Each FHIR version (DSTU1, DSTU2, STU3, R4, R4B, R5) has its own autoloader class. Version autoloaders are
registered **lazily** — they are only loaded and registered when a class from that version's namespace is first
requested.

Constructing an R4 resource by itself only activates the R4 autoloader. [Cross-version translation](./Translation)
may load other versions to select a route and construct intermediate and target resources; no manual registration
is required.

### 3. Lazy Profile Autoloaders

Versions that ship [profiles](./Profiles) add a further tier. The version autoloader registers a
`Profiles\ProfileAutoloader`, which handles the shared profile classes (`ProfileMap` and its interfaces) and lazily
registers a `PackageAutoloader` for each profile package (`USCore`, `SDC`, etc.) the first time a class in that
package's namespace is requested.

Applications that never reference a profile class incur no cost for them; applications that use US Core never load
the SDC or Xver packages.

### Registration

The built-in autoloader registers itself as soon as `Autoloader.php` is required:

```php
// At the bottom of Autoloader.php:
Autoloader::register();
```

You can also manually unregister it if needed:

```php
<?php

use DCarbone\PHPFHIRGenerated\Autoloader;

Autoloader::unregister();
```
