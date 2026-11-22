# php-fhir-generated

Pre-generated PHP classes for [HL7 FHIR](https://www.hl7.org/fhir/) resources, produced by
[dcarbone/php-fhir](https://github.com/dcarbone/php-fhir).

This library provides strongly-typed PHP models for every FHIR resource, element, and primitive across multiple FHIR
versions, along with built-in serialization, validation, and an HTTP client. For R4, generated classes for common
[profile](./Profiles) packages (US Core, SDC, SMART App Launch, and more) are also included.
[Cross-version translation (beta)](./Translation) converts typed resources between the releases listed below.

## Supported FHIR Versions

| Generated release | Documentation                                       |
|-------------------|-----------------------------------------------------|
| DSTU1 (v0.0.82)   | [DSTU1 Docs](https://hl7.org/fhir/DSTU1/index.html) |
| DSTU2 (v1.0.2)    | [DSTU2 Docs](https://hl7.org/fhir/DSTU2/index.html) |
| STU3 (v3.0.1)     | [STU3 Docs](https://hl7.org/fhir/STU3/index.html)   |
| R4 (v4.0.1)       | [R4 Docs](https://hl7.org/fhir/R4/index.html)       |
| R4B (v4.3.0)      | [R4B Docs](https://hl7.org/fhir/R4B/index.html)     |
| R5 (v5.0.0)       | [R5 Docs](https://hl7.org/fhir/R5/index.html)       |

## Requirements

- PHP 8.1+
- Extensions: `curl`, `dom`, `json`, `libxml`, `simplexml`, `xmlreader`, `xmlwriter`

## Quick Start

### Installation via Composer

```shell
composer require dcarbone/php-fhir-generated
```

### Standalone (No Composer)

1. Clone or download this repository
2. Require the root autoloader:

```php
require __DIR__ . '/src/DCarbone/PHPFHIRGenerated/Autoloader.php';
```

### Basic Example (R4)

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\Client;
use DCarbone\PHPFHIRGenerated\Client\Config;
use DCarbone\PHPFHIRGenerated\Encoding\SerializeFormatEnum;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionClient;

// Build a Patient locally
$patient = new FHIRPatient(
    id: 'patient-1',
    language: 'en-us',
    name: [
        new FHIRHumanName(given: ['Real'], family: 'Human'),
    ],
);

// Fetch a Patient from a FHIR server
$config = new Config(
    address: 'https://your-r4-fhir-server',
    defaultFormat: SerializeFormatEnum::JSON,
);
$client = new VersionClient(new Client($config), new Version());
$patient = $client->readOnePatient(resourceID: 'patient-2');
```

## Wiki Contents

- **[Configuration](./Configuration)** — Version configuration, serialization and unserialization options
- **[Constructing Types](./Constructing-Types)** — Creating FHIR resource, element, and primitive instances
- **[Serialization](./Serialization)** — Encoding and decoding resources in JSON and XML
- **[FHIR Client](./FHIR-Client)** — Using the built-in HTTP client to interact with FHIR servers
- **[Resource Parsing](./Resource-Parsing)** — Automatically parsing arbitrary FHIR responses
- **[Cross-Version Translation](./Translation)** — Translating typed resources, handling field loss, and understanding beta limitations
- **[Validation](./Validation)** — Built-in validation rules and custom rule creation
- **[Profiles](./Profiles)** — Generated profile classes, slice accessors, and automatic profile resolution
- **[Type System](./Type-System)** — Understanding the type hierarchy and interfaces
- **[Autoloading](./Autoloading)** — How class loading works with and without Composer
- **[Migrating from v2](./Migrating-from-v2)** — Upgrading application code from v2 to v4 of the PHP library

## Related Projects

- [dcarbone/php-fhir](https://github.com/dcarbone/php-fhir) — The generator that produces this library
- [HL7 FHIR Specification](https://www.hl7.org/fhir/) — The FHIR standard itself

## License

Apache-2.0 — see [LICENSE](https://github.com/dcarbone/php-fhir-generated/blob/main/LICENSE).
