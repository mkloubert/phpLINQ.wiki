A value validator is a [[callable|Callable]] that checks if a value is valid.

Such a validator has the following structure:

```php
function (mixed $value) : bool;
```

Returning `TRUE` indicates that `$value` is valid; otherwise `FALSE` has to be returned.

The default logic (represented by a `NULL` reference) always returns `TRUE`.

