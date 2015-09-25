# IEnumerable->intersect($second [, $comparer]) method

Produces the set intersection of that sequence and another (s. [Intersect()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.intersect%28v=vs.110%29.aspx)).

## Syntax

```php
public function intersect(Traversable $second
                          [, callable $equalityComparer = null ]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | [[sequence|Sequence]]  | The other sequence.  |
| $equalityComparer  | [[callable|Callable]]  | [OPTIONAL] The item comparer to use.  |

### $second

The other sequence.

### $equalityComparer

The equality comparer that checks if two items of the sequences are the same.

```php
function (mixed $item1, mixed $item2) : bool;
```

#### $item1

An item from that sequence.

#### $item2

An item from the other sequence.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3, '4', 5);
$seq2 = Enumerable::fromValues(4.0, 1, 4);

foreach ($seq1->intersect($seq2) as $item) {
    // [0] 1
    // [1] '4'
}
```

### Custom comparer (lambda expression)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3, '4', 5);
$seq2 = Enumerable::fromValues(4.0, 1, 4);

$comparer = '($x, $y) => $x === $y';

foreach ($seq1->intersect($seq2, $comparer) as $item) {
    // [0] 1
}
```

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3, '4', 5);
$seq2 = Enumerable::fromValues(4.0, 1, 4);

$comparer = function($x, $y) {
                return $x === $y;
            };

foreach ($seq1->intersect($seq2, $comparer) as $item) {
    // [0] 1
}
```