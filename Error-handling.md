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
- Errors should have a "code", that identifies the problem type;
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

__errorCode__: A string representing the specific error message, for instance: "error.users.invalid_username"

__field__: The specific field with an error (optional, as it may not apply to all cases).

__args__: Map with extra error information in the form of key-value pairs.

***
### Examples:

__a) Validation errors:__

```javascript
{
 "id": "9e74222e-02a8-4983-93d0-47c81e378457",
 "title": "Error inserting user. Please refer to https://...",
 "messageCode": "client_error.invalid_request"
 "args": [
  {
   "errorCode": "error.users.invalid_username",
   "field": "username",
   "args": {
    "minSize": 4,
    "maxSize": 12,
    "regex": "^[A-Za-z0-9_]{4,12}$"
   }
  },
  {
   "errorCode": "error.user.invalid_password",
   "field": "password",
   "rules": {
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
   "errorCode": "error.billing.complexUserRuleViolation"
   "args": {
       "key1": "value1",
       "key2": "value2"
   }
  } 
 ]
}
```

***
### Example of field constraints in code:

> We rely on an external library called `valiktor` to perform field to field validation. Check more details and source code at https://github.com/valiktor/valiktor


Say we have an entity called `Car`. In that entity we have 2 attributes: `brand` and `model`. Our business logic says that **brand cannot be empty and must have between 3 and 10 characters**. In our data class we can specify it like:

```
...
validate(Car::brand).hasSize(3, 10)
...
```

But where should we put this restrictions? Restrictions must be defined inside `rules` function of `Validatable` class. Any model/domain/DTO class that should be validated, must extend `Validatable` abstract class and **override rules method**. That's the only required thing to do int order to define restrictions.

`rules` method receives a `Validator<T>` parameter that you must use in order to validate each field. Example:
```
override fun rules(validator: Validator<Car>) {
    validator
       .validate(Car::brand)
       .hasSize(3, 10)
    validator
       .validate(Car::wheels)
       .hasSize(4, 6)
       .validateForEach { it.applyRules(this) }
}
```

In this example, we apply the previously discussed brand restriction we and a couple of new ones for `wheels`. Nothing new in the `hasSize`, but notice that we call `applyRules` inside `validateForEach`. As you can guess, for each element of wheels list this will apply the **rules** defined inside the `Wheels` class. This is very useful so you can validate nested objects at once, but set the rules independently inside each corresponding class.

