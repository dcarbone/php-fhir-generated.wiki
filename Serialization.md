This library supports serialize resources to and from JSON and XML.  Other serialization formats may be supported inthe
future, but there are currently no plans on this.

Each serialization method has its own set of configurable options that may be specified per-version. See
[Configuration](./Configuration.md) for more details.

# JSON

JSON is probably the most common form of serialization used with FHIR.  This library makes use of the standard
PHP [json](https://www.php.net/manual/en/book.json.php) extension utilities for this.
