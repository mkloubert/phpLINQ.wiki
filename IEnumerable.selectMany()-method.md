# IEnumerable->selectMany($selector) method

Projects each element of that sequence to a new [[sequence|Sequence]] and flattens the results into one flatten sequence (s. [SelectMany()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.selectmany%28v=vs.100%29.aspx)).

## Syntax

```php
public function selectMany(callable $selector) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | [[callable\|Callable]]  | The selector that transforms the current element to a [[sequence\|Sequence]].  |

### $selector

A callable that transforms the current element to a [[sequence|Sequence]].

```php
function (mixed $item,
          IIndexedItemContext $ctx) : sequence;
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

$seq = Enumerable::fromValues(1, 2, 3);

foreach ($seq->selectMany('$x => [$x, $x * 10, $x * 100]') as $item) {
    // [0] 1
    // [1] 10
    // [2] 100
    // [3] 2
    // [4] 20
    // [5] 200
    // [6] 3
    // [7] 30
    // [8] 300
}
```

### Closure

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3);
$seq2 = $seq1->selectMany(function ($x) {
                              return [$x, $x * 10, $x * 100];
                          });

foreach ($seq2 as $item) {
    // [0] 1
    // [1] 10
    // [2] 100
    // [3] 2
    // [4] 20
    // [5] 200
    // [6] 3
    // [7] 30
    // [8] 300
}
```