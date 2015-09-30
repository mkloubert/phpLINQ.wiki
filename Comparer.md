# Comparer

A comparer is a [[callable|Callable]] that checks if a left value is equal, less than or greater than a right one.

Such a comparer has the following structure:

```php
function (mixed $left, mixed $right) : int;
```

The return value has one of the following meanings:

* A value that is less than 0 indicates that `$left` is less than `$right`
* 0 indicates that both values are equal
* A value that is greater than 0 indicates that `$left` is greater than `$right`

The default logic (represented by a `NULL` reference) acts the following way:

```php
function ($x, $y) : int {
    if ($x instanceof \System\IObject) {
        if ($x instanceof \System\IComparable) {
            return $x->compareTo($y);
        }

        if ($x->equals($y)) {
            return 0;
        }
    }

    if ($y instanceof \System\IObject) {
        if ($y instanceof \System\IComparable) {
            $yComparedToX = $y->compareTo($x);
            if (\PHP_INT_MIN === $yComparedToX) {
                return \PHP_INT_MAX;
            }

            return $y->compareTo($x) * -1;
        }

        if ($y->equals($x)) {
            return 0;
        }
    }

    if ($x > $y) {
        return 1;
    }
    else if ($x < $y) {
        return -1;
    }

    return 0;
}
```
