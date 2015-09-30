# Callable

A callable in phpLINQ context can be:

* a [PHP callable](http://php.net/manual/en/language.types.callable.php)
* a [[lambda expression|Lambda expression]]

## Best practise

Be careful if you want to use function names as callables!

You should take to wrap any function to a [closure](http://php.net/manual/en/functions.anonymous.php) or a [[lambda expression|Lambda expression]], if this is possible.

An example:

```php
use \System\Linq\Enumerable;

$trimmed = Enumerable::create([' A ', 'b', 'c  ', ' d'])
                     ->select('trim');

```

You expect that the [[select()|IEnumerable.select() method]] method will submit each item as first argument to the [trim()](http://php.net/manual/en/function.trim.php) function and: that's right!

BUT: The `select()` method expects a callable with the following structure:

```php
function (mixed $item,
          IIndexedItemContext $ctx) : mixed;
```

What means that the object in `$ctx` is send as 2nd argument to `trim()`.

The target function will convert `$ctx` to a [string](http://php.net/manual/en/language.types.string.php) (in that case the full class name) and what will happen is this:

```php
// 1st item
trim(' A ', 'System.Collections.EachItemContext');
// 2nd item
trim(' b ', 'System.Collections.EachItemContext');
// 3rd item
trim(' C ', 'System.Collections.EachItemContext');
// 4th item
trim(' d', 'System.Collections.EachItemContext');
```

The best way is to wrap the use of `trim()`:

```php
$trimmed = Enumerable::create([' A ', 'b', 'c  ', ' d'])
                     ->select('$x => \trim($x)');  // MUCH BETTER!

```

Or as closure:

```php
$trimmed = Enumerable::create([' A ', 'b', 'c  ', ' d'])
                     ->select(function(string $x) : string {
                                  return \trim($x);
                              });

```

If you use a function or method, you also should add the full namespace to prevent side effects.

In some cases it makes sense to simply use function names as callables:

```php
$ordered = Enumerable::create(['a', 'c', 'e', 'b'])
                     ->order('\strcmp');
```

Functions like [strcmp](http://php.net/manual/en/function.strcmp.php) or [strcasecmp](http://php.net/manual/en/function.strcasecmp.php) expect callbacks that have the structure of an [[equality_comparer|Equality comparer]].

And this is the only thing what should never make problems.
