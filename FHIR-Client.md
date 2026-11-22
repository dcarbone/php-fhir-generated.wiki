# FHIR Client

This library includes a built-in HTTP client for interacting with FHIR servers. The client is built on PHP's
[cURL](https://www.php.net/manual/en/book.curl.php) extension and provides both low-level and high-level
convenience methods for FHIR REST operations.

## Architecture

The client system has three main components:

1. **`Client`** — A base HTTP client that executes raw `Request` objects and returns `Response` objects.
2. **`VersionClient`** — A version-specific wrapper that provides strongly-typed convenience methods for each
   resource type (e.g., `readOnePatient()`, `readOneObservation()`).
3. **`Config`** — Configuration for the base client (server address, default format, cURL options, etc.).

## Client Configuration

The
[Config](https://github.com/dcarbone/php-fhir-generated/blob/main/src/DCarbone/PHPFHIRGenerated/Client/Config.php)
class controls how the base client behaves:

| Parameter              | Type                  | Default      | Description                                                                  |
|------------------------|-----------------------|--------------|------------------------------------------------------------------------------|
| `address`              | `string`              | *(required)* | Fully qualified FHIR server address including scheme, port, and path prefix. |
| `defaultFormat`        | `SerializeFormatEnum` | `XML`        | Default serialization format for requests.                                   |
| `defaultQueryParams`   | `array`               | `[]`         | Base query params added to every request. May be overridden per-request.     |
| `curlOpts`             | `array`               | `[]`         | Base cURL options added to every request. May be overridden per-request.     |
| `parseResponseHeaders` | `bool`                | `true`       | Whether to parse HTTP response headers. Required to detect response format.  |

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\Config;
use DCarbone\PHPFHIRGenerated\Encoding\SerializeFormatEnum;

$config = new Config(
    address: 'https://hapi.fhir.org/baseR4',
    defaultFormat: SerializeFormatEnum::JSON,
    parseResponseHeaders: true,
);
```

## Creating a Client

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\Client;
use DCarbone\PHPFHIRGenerated\Client\Config;
use DCarbone\PHPFHIRGenerated\Encoding\SerializeFormatEnum;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionClient;

// 1. Create base client
$config = new Config(
    address: 'https://hapi.fhir.org/baseR4',
    defaultFormat: SerializeFormatEnum::JSON,
);
$baseClient = new Client($config);

// Or simply pass the address as a string:
$baseClient = new Client('https://hapi.fhir.org/baseR4');

// 2. Create version-specific client
$version = new Version();
$client = new VersionClient($baseClient, $version);
```

Match the `VersionClient` to the FHIR release served by the endpoint. To read a Patient from an R4 server for an
R5 application, use the R4 client to read it, then [translate the returned resource](./Translation). Changing the
client namespace does not convert the server's response.

## Reading Resources

### Read a Single Resource by ID

Each resource type has a `readOne{ResourceName}` method that fetches, validates, and unserializes the response in
one call:

```php
<?php

$patient = $client->readOnePatient(resourceID: 'example');
$observation = $client->readOneObservation(resourceID: 'blood-pressure');
```

These methods:
1. Send a GET request to `/{ResourceType}/{id}`
2. Assert the response has HTTP status 200
3. Unserialize the response body into the appropriate type

They throw `ClientErrorException` on cURL errors or `UnexpectedResponseCodeException` on non-200 status codes.

> **Note:** `readOne*` methods always return the named base type (e.g. `FHIRPatient`) and do not perform
> [profile resolution](./Profiles#automatic-profile-resolution). To resolve profiles from a server response, use the
> generic `read()` below and pass the body to `ResourceParser::parse()`.

### Generic Read

For more control, use the `read()` method which returns a raw `Response` object:

```php
<?php

use DCarbone\PHPFHIRGenerated\Versions\R4\VersionResourceTypeEnum;

$response = $client->read(
    resourceType: VersionResourceTypeEnum::PATIENT,
    resourceID: 'example',
    count: 10,
    sort: '-_lastUpdated',
);

// Check the response yourself
if ($response->getCode() === 200) {
    $body = $response->getResp();
    // Parse manually...
}
```

## Creating Resources

```php
<?php

use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRElement\FHIRHumanName;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;

$patient = new FHIRPatient(
    name: [new FHIRHumanName(given: ['New'], family: 'Patient')],
);

$response = $client->create($patient);
```

This sends a POST request to `/{ResourceType}`.

## Updating Resources

```php
<?php

// Full update (PUT) — resource must have an ID
$patient = $client->readOnePatient(resourceID: 'example');
// ... modify the patient ...
$response = $client->update($patient);
```

This sends a PUT request to `/{ResourceType}/{id}`.

## Patching Resources

```php
<?php

$response = $client->patch($patient);
```

This sends a PATCH request to `/{ResourceType}/{id}`.

## Deleting Resources

```php
<?php

use DCarbone\PHPFHIRGenerated\Versions\R4\VersionResourceTypeEnum;

// Delete by type and ID
$response = $client->delete(
    resourceType: VersionResourceTypeEnum::PATIENT,
    resourceID: 'example',
);

// Or delete a specific resource object
$response = $client->deleteResource($patient);
```

## Request Options

The `read()` method and all write methods accept several optional parameters:

| Parameter              | Type                         | Description                                   |
|------------------------|------------------------------|-----------------------------------------------|
| `format`               | `?SerializeFormatEnum`       | Override the default format for this request. |
| `queryParams`          | `?array`                     | Additional query parameters for this request. |
| `parseResponseHeaders` | `?bool`                      | Override header parsing for this request.     |
| `count`                | `?int`                       | The `_count` parameter (read operations).     |
| `sort`                 | `?string\|SortDirectionEnum` | The `_sort` parameter (read operations).      |

### Sort Direction

The `SortDirectionEnum` provides common sort options:

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\SortDirectionEnum;

// Sort by last updated descending
$response = $client->read(
    resourceType: VersionResourceTypeEnum::PATIENT,
    sort: SortDirectionEnum::LAST_UPDATED_DESC,
);

// Or use a custom sort string
$response = $client->read(
    resourceType: VersionResourceTypeEnum::PATIENT,
    sort: 'name',
);
```

## Error Handling

The client throws two types of exceptions, both extending `AbstractClientException`:

### ClientErrorException

Thrown when cURL reports an error (connection refused, timeout, DNS failure, etc.):

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\ClientErrorException;

try {
    $patient = $client->readOnePatient(resourceID: 'example');
} catch (ClientErrorException $e) {
    echo "cURL error: " . $e->getMessage();
    $response = $e->getResponse(); // Access the full Response object
}
```

### UnexpectedResponseCodeException

Thrown when the HTTP response status code does not match the expected code (200 for reads):

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\UnexpectedResponseCodeException;

try {
    $patient = $client->readOnePatient(resourceID: 'nonexistent');
} catch (UnexpectedResponseCodeException $e) {
    echo "Expected code: " . $e->getExpectedCode();
    $response = $e->getResponse();
    echo "Actual code: " . $response->getCode();
    echo "Response body: " . $response->getResp();
}
```

## Implementing a Custom Client

If you need to use a different HTTP library (e.g., Guzzle, Symfony HttpClient), implement the
[ClientInterface](https://github.com/dcarbone/php-fhir-generated/blob/main/src/DCarbone/PHPFHIRGenerated/Client/ClientInterface.php):

```php
<?php

use DCarbone\PHPFHIRGenerated\Client\ClientInterface;
use DCarbone\PHPFHIRGenerated\Client\Request;
use DCarbone\PHPFHIRGenerated\Client\Response;

class MyGuzzleClient implements ClientInterface
{
    public function exec(Request $request): Response
    {
        // Implement using your preferred HTTP library
    }
}
```

The `VersionClient` accepts any `ClientInterface` implementation, so you can swap in your custom client seamlessly:

```php
$myClient = new MyGuzzleClient(/* ... */);
$versionClient = new VersionClient($myClient, new Version());
```
