# Predicate

A predicate is a [[callable|Callable]] that checks if an item satisfies a condition.

Such a predicate has the following structure:

```php
function (mixed $item, IItemContext $ctx) : bool;
```

`TRUE` indicates that `$item` satisfies the condition; otherwise `FALSE` has to be returned.

The default logic (represented by a `NULL` reference) will always return `TRUE`.
