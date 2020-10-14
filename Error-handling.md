## Abstract:
Definition of the errors typically returned by REST APIs in the context of Waterdog projects.

## Introduction/motivation:
HTTP status codes are important, but often don't convey all the required information to a client;
In most cases the consumers are non-human API clients (web apps, mobile apps). Usually there are four broad categories of error:
- 5XX errors: which are unexpected server errors, and usually there is very little the client can do.
- 401 and 403 errors: related to authentication
- 400 errors: usually some sort of validation error/invalid payload. For these errors it is usually important to capture details like the specific validation errors that occur in the request.
- 4XX errors: other errors in the client request, usually due to resources not found (404) or errors in the content negotiation (415). For these cases the HTTP code is usually sufficient.

### Requirements:
- Machine readable format: JSON;
- Errors should have a "type", that identifies the problem type;
- Human friendly error info: the goal is to help the programmer of the client app to understand the error. The decision to surface that - information to the end user, rests on the client;
- Format should have optional parameters to describe the specifics of an error, especially for the HTTP status 400 family of errors;

### References:
- https://tools.ietf.org/html/rfc7807

## Proposed format:

The proposed format does not strictly follow the RFC 7807 because in smaller projects it is uncommon to be able to provide meaningful URIs for error documentation. However it is trivial to update this class in order to comply with said RFC.

__id__: Unique identifier of the error occurrence.

__title__: A human friendly string that can help the programmer 

__messageCode__: A string representing the generic i18n error code to be translated in the client. It should follow a "standard" format, for example: "client_error.not_found" to capture 404 errors.

__errors__: Optional list detailing all specific error information, e.g. specific invalid fields in a request.

> Each element of the errors list has an **errorCode**, **args** and an optional **field**. You can see 2 error scenarios in the examples below: `complexUserRuleViolation` and `invalidInput`. Error types should be extended/created according the need of each specific project, these are only basic examples.

__errorCode__: A string representing the specific type of error, for instance: invalidInput.

__field__: The specific field with an error (optional, as it may not apply to all cases).

__violations__: Array of __args__ that have triggered the error.

__args__: Map with extra error information in the form of key-value pairs.

***
### Examples:

__a) Validation errors:__

```javascript
{
 "id": "9e74222e-02a8-4983-93d0-47c81e378457",
 "title": "Error inserting user. Please refer to https://...",
 "messageCode": "client_error.invalid_request"
 "errors": [
  {
   "errorCode": "InvalidInput",
   "field": "username",
   "violations": ["minSize", "regex"]
   "args": {
    "minSize": 4,
    "maxSize": 12,
    "regex": "^[A-Za-z0-9_]{4,12}$"
   }
  },
  {
   "errorCode": "InvalidInput",
   "field": "password",
   "violations": ["minSize"]
   "args": {
    "minSize": 10
   }
  }
 ]
}
```

__b) Generic business rule violation:__

```javascript
{
 "id": "9e74222e-02a8-4983-93d0-47c81e378457",
 "title": "Operation not allowed for user. Please refer to https://...",
 "messageCode": "client_error.operation_not_allowed",
 "errors": [
  {
   "errorCode": "complexUserRuleViolation"
   "args": {
       "key1": "value1",
       "key2": "value2"
   }
  } 
 ]
}
```
