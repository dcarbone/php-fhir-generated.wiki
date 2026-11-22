# Migrating from v2 to v4

This page describes all breaking changes between v2 and v4 of
[dcarbone/php-fhir-generated](https://github.com/dcarbone/php-fhir-generated).
v4 is a ground-up redesign that takes advantage of modern PHP and adds several new capabilities; nearly every
surface of the library changed.

---

## Quick Reference

| Area                          | v2                                                     | v4                                                                                  |
|-------------------------------|--------------------------------------------------------|-------------------------------------------------------------------------------------|
| PHP requirement               | `>= 5.4`                                               | `^8.1`                                                                              |
| Composer package              | `dcarbone/php-fhir-generated` `^2`                     | `dcarbone/php-fhir-generated` `^4`                                                  |
| PSR autoload style            | PSR-0                                                  | PSR-4                                                                               |
| FHIR versions                 | DSTU1, DSTU2, STU3, R4                                 | DSTU1, DSTU2, STU3, R4, **R4B**, **R5**                                             |
| Root namespace                | `DCarbone\PHPFHIRGenerated\{VERSION}\`                 | `DCarbone\PHPFHIRGenerated\Versions\{VERSION}\`                                     |
| Type base interface           | `PHPFHIRTypeInterface`                                 | `TypeInterface`                                                                     |
| Constructor pattern           | Array-based `__construct($data = null)`                | Named typed arguments                                                               |
| `jsonSerialize()` return type | `array`                                                | `\stdClass`                                                                         |
| JSON unserialization          | `new FHIRFoo(json_decode($json, true))`                | `FHIRFoo::jsonUnserialize($json)` or `FHIRFoo::jsonUnserialize(json_decode($json))` |
| XML unserialization           | `FHIRFoo::xmlUnserialize($sxe)` via `SimpleXMLElement` | `FHIRFoo::xmlUnserialize($xmlString, $config)`                                      |
| Response/resource parsing     | Per-version `PHPFHIRResponseParser`                    | Static `ResourceParser::parse(VersionInterface, $input)`                            |
| Built-in HTTP client          | ❌ None                                                | ✅ `VersionClient` / `Client`                                                       |
| Validation rules API          | `_getValidationRules()`                                | `_getFHIRValidationRules()` + custom rules API                                      |
| Constants class               | `PHPFHIRConstants` (per version)                       | `VersionConstants` (per version) + shared `Constants`                               |
| Autoloader (standalone)       | `PHPFHIRAutoloader::init()` per version                | Single `Autoloader::register()`                                                     |

---

## PHP Version

v2 supported PHP `>= 5.4`. v4 requires PHP `^8.1` and declares `strict_types=1` throughout. Type declarations,
named arguments, enums, union types, and other modern PHP features are used extensively.

---

## Composer Installation

Both v2 and v4 are the same Composer package. Update your version constraint:

```shell
# v2
composer require dcarbone/php-fhir-generated:^2

# v4
composer require dcarbone/php-fhir-generated:^4
```

---

## Namespace Changes

The most pervasive change is the addition of a `Versions\` path segment. Every version-specific class gains this
prefix:

```php
// v2
use DCarbone\PHPFHIRGenerated\R4\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\R4\FHIRResource\FHIRDomainResource\FHIRPatient;
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRTypeInterface;
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRConstants;
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRTypeMap;
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRResponseParser;

// v4
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;
use DCarbone\PHPFHIRGenerated\Types\TypeInterface;            // shared across all versions
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionConstants;
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionTypeMap;
use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
```

The pattern for all FHIR types is:

```
// v2
DCarbone\PHPFHIRGenerated\{VERSION}\{path\to\FHIRType}

// v4
DCarbone\PHPFHIRGenerated\Versions\{VERSION}\Types\{path\to\FHIRType}
```

Shared infrastructure (interfaces, encoders, client, validation) moved to top-level namespaces that are no longer
version-specific:

| v2 namespace                                                    | v4 namespace                                                |
|-----------------------------------------------------------------|-------------------------------------------------------------|
| `DCarbone\PHPFHIRGenerated\R4\PHPFHIRTypeInterface`             | `DCarbone\PHPFHIRGenerated\Types\TypeInterface`             |
| `DCarbone\PHPFHIRGenerated\R4\PHPFHIRCommentContainerInterface` | `DCarbone\PHPFHIRGenerated\Types\CommentContainerInterface` |
| `DCarbone\PHPFHIRGenerated\R4\PHPFHIRContainedTypeInterface`    | `DCarbone\PHPFHIRGenerated\Types\ContainedTypeInterface`    |
| `DCarbone\PHPFHIRGenerated\R4\PHPFHIRResponseParser`            | `DCarbone\PHPFHIRGenerated\Encoding\ResourceParser`         |

---

## Autoloading

### Without Composer

v2 shipped one `PHPFHIRAutoloader.php` per FHIR version, each with its own `init()` method:

```php
// v2 — call once per version you use
require __DIR__ . '/path/to/R4/PHPFHIRAutoloader.php';
\DCarbone\PHPFHIRGenerated\R4\PHPFHIRAutoloader::init();
```

v4 ships a single top-level `Autoloader` that lazily delegates to per-version autoloaders:

```php
// v4 — one call covers all versions
require __DIR__ . '/src/DCarbone/PHPFHIRGenerated/Autoloader.php';
\DCarbone\PHPFHIRGenerated\Autoloader::register();
```

### With Composer

No changes are required; Composer handles everything in both versions.

---

## Constructing Types

### The v2 array constructor pattern

v2 constructors accepted a single `array|null $data` argument. Every field was passed by its FHIR JSON key name:

```php
// v2
$name = new FHIRHumanName([
    'family' => 'Smith',
    'given'  => ['John', 'William'],
    'use'    => 'official',
]);

$patient = new FHIRPatient([
    'id'     => 'patient-1',
    'active' => true,
    'name'   => [$name],
]);
```

Nested types could be passed as either an already-constructed object **or** as a nested associative array, which
the constructor would internally wrap:

```php
// v2 — nested array is auto-wrapped
$patient = new FHIRPatient([
    'id'   => 'patient-1',
    'name' => [
        ['family' => 'Smith', 'given' => ['John']],
    ],
    'address' => [
        [
            'use'        => 'home',
            'line'       => ['123 Main St'],
            'city'       => 'Springfield',
            'state'      => 'IL',
            'postalCode' => '62701',
            'country'    => 'US',
        ],
    ],
]);
```

### The v4 named-argument constructor pattern

v4 constructors use strongly-typed named parameters. Passing a PHP scalar directly is always valid — you do
**not** need to wrap values in primitive wrapper types manually.

```php
// v4 — named arguments, plain scalars accepted
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

$name = new FHIRHumanName(
    family: 'Smith',
    given:  ['John', 'William'],
    use:    'official',
);

$patient = new FHIRPatient(
    id:     'patient-1',
    active: true,
    name:   [$name],
);
```

Because v4 uses proper named parameters, you only ever have to supply the fields you actually need — there is no
positional `null`-padding and no need to remember field ordering.

### Scalar field types

All primitive-backed fields accept the raw PHP scalar, the primitive wrapper class, or the full element wrapper
class. All three forms below are equivalent:

```php
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRString;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRStringPrimitive;

// plain PHP string — simplest
$name = new FHIRHumanName(family: 'Smith');

// primitive wrapper
$name = new FHIRHumanName(family: new FHIRStringPrimitive('Smith'));

// element wrapper (useful when you also need to set extensions on the field)
$name = new FHIRHumanName(family: new FHIRString(value: 'Smith'));
```

The same rule applies to `bool`, `int`, and `float` scalars:

```php
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

// plain bool
$patient = new FHIRPatient(active: true);

// plain int for a choice[x] field
$patient = new FHIRPatient(multipleBirthInteger: 2);
```

### Code / enum fields

v2 accepted the raw string value for code fields. v4 still accepts a plain string, but also accepts the generated
constrained-primitive list class or the full element wrapper:

```php
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRAdministrativeGender;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRCodePrimitive\FHIRAdministrativeGenderList;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

// v2 — raw string
$patient = new FHIRPatient(['gender' => 'female']);

// v4 — plain string (simplest, and validation behaviour is identical)
$patient = new FHIRPatient(gender: 'female');

// v4 — constrained primitive wrapper
$patient = new FHIRPatient(gender: new FHIRAdministrativeGenderList('female'));

// v4 — full element wrapper (useful when you also need to set extensions on the field)
$patient = new FHIRPatient(gender: new FHIRAdministrativeGender(value: 'female'));
```

The `FHIRAdministrativeGenderList` class (and all other `*List` primitives) do not define named constants for
their allowed values, and using one does not change when or how validation runs — all three forms above are
validated identically when `_getValidationErrors()` is called.

### Collection fields (multi-value)

Fields that hold multiple values accept any iterable. Each element in the iterable follows the same scalar-or-wrapper
rule described above:

```php
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRAddress;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRIdentifier;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

// v2 — nested associative arrays
$patient = new FHIRPatient([
    'identifier' => [
        ['system' => 'https://example.org/mrn', 'value' => 'MRN-001'],
    ],
    'name' => [
        ['use' => 'official', 'family' => 'Smith', 'given' => ['John']],
    ],
    'address' => [
        [
            'use'        => 'home',
            'line'       => ['123 Main St'],
            'city'       => 'Springfield',
            'state'      => 'IL',
            'postalCode' => '62701',
            'country'    => 'US',
        ],
    ],
    'active' => true,
]);

// v4 — named arguments, nested types constructed explicitly
$patient = new FHIRPatient(
    active: true,
    identifier: [
        new FHIRIdentifier(
            system: 'https://example.org/mrn',
            value:  'MRN-001',
        ),
    ],
    name: [
        new FHIRHumanName(
            use:    'official',
            family: 'Smith',
            given:  ['John'],
        ),
    ],
    address: [
        new FHIRAddress(
            use:        'home',
            line:       ['123 Main St'],
            city:       'Springfield',
            state:      'IL',
            postalCode: '62701',
            country:    'US',
        ),
    ],
);
```

### Using setters instead of the constructor

v2 also supported building types field-by-field with setter methods. Those setter methods still exist in v4 with
the same names, so code that uses the setter pattern typically needs only a namespace change:

```php
// v2 — setter pattern
$name = new FHIRHumanName();
$name->setFamily('Smith');
$name->addGiven('John');
$name->setUse('official');

$patient = new FHIRPatient();
$patient->setId('patient-1');
$patient->setActive(true);
$patient->addName($name);

// v4 — setter pattern (identical method names, just update the namespace)
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

$name = new FHIRHumanName();
$name->setFamily('Smith');
$name->addGiven('John');
$name->setUse('official');

$patient = new FHIRPatient();
$patient->setId('patient-1');
$patient->setActive(true);
$patient->addName($name);
```

Setters are the least disruptive migration path if you have a large amount of existing construction code and want
to limit the scope of changes.

---

## JSON Serialization

### Encoding

Both v2 and v4 implement `\JsonSerializable`, so `json_encode($type)` works in both. The difference is the
internal return type of `jsonSerialize()`:

- **v2** — returns `array`
- **v4** — returns `\stdClass`

Code that directly calls `$type->jsonSerialize()` and then treats the result as an `array` will need updating.

```php
// v2 — result is array
$arr = $patient->jsonSerialize();
echo $arr['id'];

// v4 — result is \stdClass
$obj = $patient->jsonSerialize();
echo $obj->id;

// Both — safe to json_encode regardless
echo json_encode($patient, JSON_PRETTY_PRINT);
```

### Decoding (Unserialization)

v2 fed a decoded array directly into the constructor:

```php
// v2
$data = json_decode($json, true);          // associative array
$patient = new FHIRPatient($data);
```

v4 provides a static `jsonUnserialize()` method on every type that accepts either a JSON string or a pre-decoded
`\stdClass`:

```php
// v4 — from a JSON string
$patient = FHIRPatient::jsonUnserialize($json);

// v4 — from a pre-decoded \stdClass
$patient = FHIRPatient::jsonUnserialize(json_decode($json));

// v4 — with custom unserialization config
use DCarbone\PHPFHIRGenerated\Encoding\UnserializeConfig;
$config = new UnserializeConfig(jsonDecodeMaxDepth: 256);
$patient = FHIRPatient::jsonUnserialize($json, $config);
```

Note that passing an associative array (as produced by `json_decode($json, true)`) is **not** accepted —
use either the raw JSON string or a `\stdClass` from `json_decode($json)`.

---

## XML Serialization

### Encoding

v2 used `SimpleXMLElement` directly:

```php
// v2
$sxe = $patient->xmlSerialize();           // returns SimpleXMLElement
$xml = $sxe->saveXML();
```

v4 uses its own `XMLWriter` helper; the top-level call returns a string:

```php
// v4
$xml = $patient->xmlSerialize();           // returns string
```

You can pass a `SerializeConfig` to control namespace output:

```php
use DCarbone\PHPFHIRGenerated\Encoding\SerializeConfig;
use DCarbone\PHPFHIRGenerated\Versions\VersionConfig;

$versionConfig = new VersionConfig(
    serializeConfig: new SerializeConfig(rootXMLNS: 'http://hl7.org/fhir'),
);
$version = new \DCarbone\PHPFHIRGenerated\Versions\R4\Version($versionConfig);
```

### Decoding (Unserialization)

v2 accepted a `SimpleXMLElement` instance or an XML string:

```php
// v2
$sxe = new SimpleXMLElement($xml);
$patient = FHIRPatient::xmlUnserialize($sxe);
// — or —
$patient = FHIRPatient::xmlUnserialize($xml);
```

v4 accepts a string or `\DOMDocument`/`\SimpleXMLElement` and optionally an `UnserializeConfig`:

```php
// v4 — from a string
$patient = FHIRPatient::xmlUnserialize($xml);

// v4 — with custom libxml options
use DCarbone\PHPFHIRGenerated\Encoding\UnserializeConfig;
$config = new UnserializeConfig(libxmlOpts: LIBXML_NONET);
$patient = FHIRPatient::xmlUnserialize($xml, $config);
```

---

## Resource / Response Parsing

v2 provided a per-version `PHPFHIRResponseParser` that automatically detected the format and resolved the resource
type from `resourceType` (JSON) or the root XML element name:

```php
// v2
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRResponseParser;
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRResponseParserConfig;

$config = new PHPFHIRResponseParserConfig();
$parser = new PHPFHIRResponseParser($config);
$resource = $parser->parse($responseBody);
```

v4 replaces this with the static `ResourceParser::parse()` method, which requires a `VersionInterface` instance
to look up type maps:

```php
// v4
use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;

$version  = new Version();
$resource = ResourceParser::parse($version, $responseBody);   // string, array, \stdClass, \SimpleXMLElement, or \DOMDocument
```

---

## HTTP Client

v2 did not include an HTTP client. v4 ships a full cURL-based FHIR REST client.

```php
// v4
use DCarbone\PHPFHIRGenerated\Client\Client;
use DCarbone\PHPFHIRGenerated\Client\Config;
use DCarbone\PHPFHIRGenerated\Encoding\SerializeFormatEnum;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionClient;

$config = new Config(
    address: 'https://hapi.fhir.org/baseR4',
    defaultFormat: SerializeFormatEnum::JSON,
);

$client = new VersionClient(new Client($config), new Version());
$patient = $client->readOnePatient(resourceID: 'example');
```

See the [FHIR Client](FHIR-Client) wiki page for the full API.

---

## Validation

The method name for running validation is the same in both versions, but additional introspection and
customisation methods were added in v4.

```php
// Both v2 and v4 — run validation
$errors = $resource->_getValidationErrors();
```

v2 also exposed `_getValidationRules()` (renamed in v4):

```php
// v2
$rules = $resource->_getValidationRules();

// v4 — three separate methods
$fhirRules   = $resource->_getFHIRValidationRules();   // rules from the FHIR schema
$customRules = $resource->_getCustomValidationRules();  // rules you have added
$allRules    = $resource->_getCombinedValidationRules(); // merged result
```

v4 also provides runtime per-instance customisation of validation rules — something that did not exist in v2:

```php
// v4 only — add or override a rule at runtime
$resource->_setFieldValidationRules('name', ['min_occurs' => 1]);

// disable a single rule
$resource->_setFieldValidationRule('name', 'min_occurs', null);
```

See the [Validation](Validation) wiki page for full details.

---

## Type Interfaces

### Primary type interface

```php
// v2 — PHPFHIRTypeInterface
$type->_getFHIRTypeName();
$type->_getFHIRXMLNamespace();
$type->_setFHIRXMLNamespace($ns);
$type->_getFHIRXMLElementDefinition();
$type->_getValidationRules();
$type->_getValidationErrors();
$type->xmlSerialize($sxe, $libxmlOpts);
static::xmlUnserialize($sxe, $type, $libxmlOpts);
$type->jsonSerialize();        // returns array

// v4 — TypeInterface
$type->_getFHIRTypeName();     // unchanged
$type->_getFHIRVersion();      // new — returns FHIRVersion value object
$type->_getValidationErrors(); // unchanged name, richer return structure
$type->jsonSerialize();        // returns \stdClass

static::jsonUnserialize($json, $config);  // new static factory
$type->xmlSerialize($config);             // returns string (not SimpleXMLElement)
static::xmlUnserialize($xml, $config);    // accepts string / DOMDocument / SimpleXMLElement
```

### XML namespace handling

v2 used per-instance `_setFHIRXMLNamespace()` to override the XML namespace. In v4 this is done through
`SerializeConfig` at the version (or call site) level, not on individual type instances.

---

## Constants

v2 packed all version-specific string constants into a single `PHPFHIRConstants` class:

```php
// v2
use DCarbone\PHPFHIRGenerated\R4\PHPFHIRConstants;

echo PHPFHIRConstants::TYPE_NAME_PATIENT;
echo PHPFHIRConstants::JSON_FIELD_RESOURCE_TYPE;
```

v4 splits these into per-version `VersionConstants` for FHIR type names, and a shared top-level `Constants` for
general library constants:

```php
// v4
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionConstants;
use DCarbone\PHPFHIRGenerated\Constants;

echo VersionConstants::TYPE_NAME_PATIENT;
echo Constants::JSON_FIELD_RESOURCE_TYPE;
```

---

## New FHIR Versions

v4 adds support for two FHIR versions that were not present in v2:

| Version | FHIR spec | Namespace root                            |
|---------|-----------|-------------------------------------------|
| R4B     | v4.3.0    | `DCarbone\PHPFHIRGenerated\Versions\R4B\` |
| R5      | v5.0.0    | `DCarbone\PHPFHIRGenerated\Versions\R5\`  |

Upgrading the PHP library does not require changing the FHIR release of your data. If you also need to move
resources between releases, parse them using their original FHIR version and use
[cross-version translation (beta)](./Translation) in package v4.3.1 or later.

---

## Configuration

v2 had only `PHPFHIRResponseParserConfig` for controlling XML parsing options. v4 introduces a proper
configuration layer split into serialization and unserialization concerns:

```php
use DCarbone\PHPFHIRGenerated\Encoding\SerializeConfig;
use DCarbone\PHPFHIRGenerated\Encoding\UnserializeConfig;
use DCarbone\PHPFHIRGenerated\Versions\VersionConfig;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;

$config = new VersionConfig(
    unserializeConfig: new UnserializeConfig(
        libxmlOpts:        LIBXML_NONET,
        jsonDecodeMaxDepth: 256,
    ),
    serializeConfig: new SerializeConfig(
        rootXMLNS: 'http://hl7.org/fhir',
    ),
);

$version = new Version($config);
```

See the [Configuration](Configuration) wiki page for a full reference.

---

## Migration Checklist

- [ ] Upgrade PHP to `^8.1`
- [ ] Update the `dcarbone/php-fhir-generated` version constraint in `composer.json` to `^4`
- [ ] Update all `use` import statements: add `Versions\` and `Types\` path segments
- [ ] Replace `new FHIRFoo(['field' => ...])` with `new FHIRFoo(field: ...)`
- [ ] Replace `new FHIRFoo(json_decode($json, true))` with `FHIRFoo::jsonUnserialize($json)` or `FHIRFoo::jsonUnserialize(json_decode($json))`
- [ ] Update `$obj->xmlSerialize()` calls — result is now a `string`, not a `SimpleXMLElement`
- [ ] Replace `PHPFHIRResponseParser::parse()` with `ResourceParser::parse($version, $input)`
- [ ] Replace `PHPFHIRAutoloader::init()` with `Autoloader::register()` (standalone only)
- [ ] Replace `PHPFHIRConstants::` with `VersionConstants::` / `Constants::`
- [ ] Replace `_getValidationRules()` with `_getFHIRValidationRules()`
- [ ] Review any code that calls `jsonSerialize()` directly and expects an `array` — it now returns `\stdClass`
- [ ] Remove any `_setFHIRXMLNamespace()` calls; configure via `SerializeConfig` instead
