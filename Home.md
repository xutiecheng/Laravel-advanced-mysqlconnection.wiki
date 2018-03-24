### Usage

In AppServiceProvider::boot(), add following code

```
DB::listen(function (AsgardQueryExecuted $query) {
    Log::debug(json_encode($query, JSON_PRETTY_PRINT));
});
```

and 
```
Connection::resolverFor('mysql', function ($connection, $database, $prefix, $config) {
    return new AsgardMySqlConnection($connection, $database, $prefix, $config);
});
```
to AppServiceProvider::register()