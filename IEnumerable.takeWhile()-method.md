# IEnumerable->takeWhile($predicate) method

Takes elements in that sequence as long as a specified condition is true (s. [TakeWhile()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.takewhile%28v=vs.100%29.aspx)).

## Syntax

```php
public function takeWhile(callable $predicate) : IEnumerable;
```

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | [[callable|Callable]]  | The condition to use.  |

### $predicate

The callable has the following structure:

```php
function (mixed $item, IIndexedItemContext $ctx) : bool;
```

#### $item

The current item.

#### $ctx

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item`.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Lambda expression

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create([239, 5979, 22, 1]);

foreach ($seq->takeWhile('$x => $x != 22') as $item) {
    // [0] 239
    // [1] 5979
}
```

### Closure

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create([239, 5979, 22, 1]);

foreach ($seq->takeWhile(function ($x) {
                             return $x != 22;
                         }) as $item) {
    // [0] 239
    // [1] 5979
}
```