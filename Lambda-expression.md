# Lambda expression

A lambda expression is a [[callable|Callable]] as string that will be converted to a [closure](http://php.net/manual/en/functions.anonymous.php).

The following function

```php
function ($a, $b) {
    return $a + $b;
}
```

can be translated to

`($a, $b) => $a + $b`

or shorter

`$a, $b => $a + $b`

If you need more lines for the function body, you can simply use brackets (`{}`):

```
($a, $b) => {
    $sum = $a + $b;

    return $sum;
}
```

## Lambdas without arguments

A function that has no arguments

```php
function () {
    return mt_rand();
}
```

can be translated to

```
() => mt_rand()
```

## Best practise

Only use `'` (single quotes) to define a lambda expression:

```php
$calSum = '($a, $b) => $a + $b';
```

Otherwise you can (and will) get problems with the "variable parsing" feature of PHP if you use double quotes (`"`)!

## Outer variables

It is NOT possible to use outer variables from execution context!

Use a closure instead.

