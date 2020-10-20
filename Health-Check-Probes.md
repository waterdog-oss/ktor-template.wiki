# Ktor template probes

By default we have 2 probes endpoints:

* `/liveness`
   * Will return 200OK if ktor is running correctly
* `readiness`
   * Will return 200OK if ktor was able to access database

## Liveness response
```
{
    "alive": true
}
```

## Readiness response

```
{
    "database": true
}
```

## Custom probes

Any additional prob can be added with `customCheck` method. This method receives 3 arguments:
* url
* name
   * this will be the content of the json response. For instance, liveness prob could be defined by `customCheck("/liveness", "alive") { true }`
* check
   * the actual function that will tell if this this prob is ok or not
   * must return a boolean





