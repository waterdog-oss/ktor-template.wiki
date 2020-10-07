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

__type__: A string representing the type of error. It should follow a "standard" format, for example: "error.notFound" to capture 404 errors.

__title__: A human friendly string that can help the programmer 

__meta-data__: optional object detailing any error specific meta information, e.g. specific invalid fields in a request.

### Examples:

__a) Validation errors:__

```javascript
{
 "type": "user.errors.invalid",
  "title": "Some user fields are invalid. Please refer to https://...",
 "meta-data": {
  "validation-errors": [
   {
    "field": "username",
    "title": "The username should be unique",
    "type": "user.errors.username.unique"
   },
   {
    "field": "password",
    "title": "The password has a minimum length of X.",
    "type": "user.errors.password.minSize",
    "args": {
     "minSize": 10
    }
   }
  ]
 }
}
```

__b) Generic business rule violation:__

```javascript
{
  "type": "user.errors.complexUserRuleViolation",
   "title": "Request failed due to violation of rule 42. Please refer to https://...",
  "meta-data": {
   "error-detail":  {
     "key1": "value1",
     "key2": "value2"  
  } 
 }
}
```
