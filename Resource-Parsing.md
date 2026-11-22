# Resource Parsing

When you don't know the resource type ahead of time — for example, when processing arbitrary FHIR server responses or
reading resources from storage — the
[ResourceParser](https://github.com/dcarbone/php-fhir-generated/blob/main/src/DCarbone/PHPFHIRGenerated/Encoding/ResourceParser.php)
class can automatically detect the resource type and unserialize the data. It does **not** detect the FHIR
release: pass the version that produced the payload. To obtain an R5 resource from R4 JSON or XML, parse it
as R4 first, then pass the typed result to the [cross-version translator](./Translation).

## Basic Usage

The `ResourceParser::parse()` method accepts a wide range of input types and returns a `ResourceTypeInterface`
instance:

```php
<?php

use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;

$version = new Version();

// Parse a raw JSON string
$json = '{"resourceType": "Patient", "id": "example"}';
$resource = ResourceParser::parse($version, $json);
// $resource is an instance of FHIRPatient

// Parse a raw XML string
$xml = '<Patient><id value="example"/></Patient>';
$resource = ResourceParser::parse($version, $xml);
// $resource is an instance of FHIRPatient
```

## Supported Input Types

`ResourceParser::parse()` accepts the following input types:

| Input Type          | Behavior                                                                                        |
|---------------------|-------------------------------------------------------------------------------------------------|
| `null`              | Returns `null`.                                                                                 |
| `string`            | Auto-detects JSON or XML by first character (`{`/`[` = JSON, `<` = XML) and parses accordingly. |
| `array`             | Converts to `\stdClass` and parses as JSON.                                                     |
| `\stdClass`         | Parses as decoded JSON. Requires a `resourceType` property.                                     |
| `\SimpleXMLElement` | Parses as XML. Uses the root element name to determine the FHIR type.                           |
| `\DOMDocument`      | Converts to `\SimpleXMLElement` and parses as XML.                                              |

## Targeted Parsing Methods

For cases where you already know the format, use a more specific method to avoid the auto-detection overhead:

```php
<?php

use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;

$version = new Version();

// JSON only
$resource = ResourceParser::parseJSON($version, $jsonString);

// XML only
$resource = ResourceParser::parseXML($version, $xmlString);

// Pre-decoded JSON (\stdClass)
$decoded = json_decode($jsonString);
$resource = ResourceParser::parseStdClass($version, $decoded);

// SimpleXMLElement
$sxe = new \SimpleXMLElement($xmlString);
$resource = ResourceParser::parseSimpleXMLElement($version, $sxe);

// DOMDocument
$dom = new \DOMDocument();
$dom->loadXML($xmlString);
$resource = ResourceParser::parseDOMDocument($version, $dom);

// PHP array
$resource = ResourceParser::parseArray($version, ['resourceType' => 'Patient', 'id' => 'example']);
```

## How Type Detection Works

### JSON

For JSON input, the parser looks for the `resourceType` property on the decoded `\stdClass`. It then queries the
version's `VersionTypeMap` to resolve the FHIR type name to a PHP class:

```json
{
    "resourceType": "Patient",
    "id": "example"
}
```

In this example, `"Patient"` is looked up in the type map, which resolves to
`DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient`.

If `resourceType` is missing, a `\DomainException` is thrown.

### XML

For XML input, the parser uses the root element's name to determine the type:

```xml
<Patient>
    <id value="example"/>
</Patient>
```

Here, the element name `Patient` is looked up in the type map. If the element name does not match any known type,
an `\UnexpectedValueException` is thrown.

## Configuration

The `ResourceParser` uses the `UnserializeConfig` from the `Version` object's `VersionConfig`. This means any
custom libxml options or JSON decode settings configured on the version will be respected automatically.

See [Configuration](./Configuration) for details on configuring these options.

## Profile Resolution

When `profileResolution` is set to `AUTO` on the `UnserializeConfig`, the parser inspects the resource's
`meta.profile` and, if a declared profile matches a generated profile class for that resource type, instantiates the
profile class instead of the base type:

```php
<?php

use DCarbone\PHPFHIRGenerated\Encoding\ProfileResolutionEnum;
use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
use DCarbone\PHPFHIRGenerated\Encoding\UnserializeConfig;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;
use DCarbone\PHPFHIRGenerated\Versions\VersionConfig;

$version = new Version(new VersionConfig(
    unserializeConfig: new UnserializeConfig(profileResolution: ProfileResolutionEnum::AUTO),
));

// Returns USCorePatientProfile if meta.profile declares the US Core Patient profile
$patient = ResourceParser::parse($version, $json);
```

Resolution also applies to Bundle entries and contained resources. It does **not** apply to a type's own
`jsonUnserialize()` / `xmlUnserialize()` methods or to the `VersionClient::readOne*()` methods.

See [Profiles](./Profiles#automatic-profile-resolution) for the full set of options controlling unknown, ambiguous,
version-mismatched, and violated profiles.

## Error Handling

| Exception                   | Cause                                                                                                                          |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `\DomainException`          | JSON input is missing the `resourceType` key, or JSON is malformed.                                                            |
| `\UnexpectedValueException` | The `resourceType` (JSON) or root element name (XML) does not map to a known type.                                             |
| `\UnexpectedValueException` | String input does not start with a recognized JSON or XML character.                                                           |
| `\UnexpectedValueException` | A declared profile is unknown, ambiguous, version-mismatched, or violated and the matching `onProfile*` option is `EXCEPTION`. |
