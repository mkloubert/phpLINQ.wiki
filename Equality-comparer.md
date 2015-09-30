# Equality comparer

An equality comparer is a [[callable|Callable]] that checks if two values are the same / equal.

Such a comparer has the following structure:

```php
function (mixed $item1, mixed $item2) : bool;
```

Returning `TRUE` indicates that both values are equal; otherwise `FALSE` has to be returned.

The default logic is to check values by `==` operator or the `equals()` method of an object:

```php
function ($x, $y) : bool {
    if ($x instanceof \System\IObject) {
        return $x->equals($y);
    }
    else if ($y instanceof \System\IObject) {
        return $y->equals($x);
    }

    return $x == $y;
}
```

This can be defined by submitting a `NULL` reference as value for the comparer.

On the other hand you can use `TRUE` if you want to use the `===` operator:

```php
function ($x, $y) : bool {
    return $x === $y;
}
```
