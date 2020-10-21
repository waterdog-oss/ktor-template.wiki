## Abstract:
Definition of the format for the REST APIs versioning in the context of Waterdog projects.

## Introduction/motivation:
APIs are subject to changes over time either by new strategies or business changes, and we should accept and prepare for it from the beginning. Over time we may need to change our underlying services and data repositories, but the method that API consumers follow to access a particular resource should not change once a resource scheme becomes public and therefore is final.

### Requirements:
- The proposed strategy should be prepared to allow changes to the URI, method, parameters and payloads.
- New or unknown fields in payloads and parameters should not cause errors for consumers. Instead use default values when a new field is added, and if there is a need for a breaking change a new version should be released.
- Before removing an URI we should first issue a deprecation warning and continue to support it for a fixed period of time to allow consumers to modify their code instead of breaking unexpectedly.

### References:
- https://www.rfc-editor.org/rfc/rfc8594.html
- https://tools.ietf.org/id/draft-dalal-deprecation-header-01.html

## Proposed format:

### URI version:

__/v{version}/resource__: Version specified as part of the URI (e.g. `/v1/resource/`)

### Content Type format:

__/v{version}/resource?format={format}__: Specifies response format as a query filter (e.g. `/v1/resource?format=csv`). This is an optional parameter and by default it should be JSON

### Deprecation warning:
Documentation and changelogs should include the Deprecation warning and its effective date. We can also include this information in the response headers of deprecated URIs:

```
Deprecation: Sun, 11 Nov 2018 23:59:59 GMT
Sunset: Wed, 11 Nov 2020 23:59:59 GMT
Link: <https://developer.example.com/deprecation>; rel="deprecation"; type="text/html"
```

### URI Change:
When there is a need to change an URI we may use 30x HTTP status codes that indicate redirection that are used in conjunction with `Location` header:
- 301 Moved permanently
- 302 Found

### Versionless URI:
To go around REST guidelines that state URI should not change over time (i.e. every time a new version is released a new URI has to be released), we may decide to implement a versionless URI that links to the latest version of the API (e.g. `/resource` is an alias to `/v2/resource` and `/latest/resource`). 

Using this approach, forces developers to develop against the latest version and committing themselves to maintain and protect the application from eventual API changes that might break the current implementation.

### Choice notes
There are other alternatives for API versioning, like using `Accept` header to indicate the version and format (e.g. `application/vnd.ktortemplate.v1+json`), but the decision was made to follow with the URI approach due to the visibility it gives:
- Developers see immediately the version in use just by looking at the URI
- Frameworks works out of the box with URIs. Custom parsing has to be done to parse headers to extract application version and format.
- Cloud monitoring tools also work out of the box with URIs. Some providers may be incompatible with version monitoring using the `Accept` header.

## Implementation examples:

__a) Different routes for the same resource:__

```
install(Routing) {
  carRoutesV1()
  carRoutesLatest()
}
```

__b) Accepting different formats:__

```
val version = ApiVersion.V1

get("/$version/cars") {
  ...
  when (context.call.parameters["format"]) {
    "json" -> ...
    "csv" -> ...
  }
}

```

