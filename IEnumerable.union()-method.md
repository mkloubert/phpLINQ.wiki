# IEnumerable->union($second [, $comparer]) method

Produces the set union of that sequence and another (s. [Union()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.union%28v=vs.100%29.aspx)).

## Syntax

```php
public function union(sequence $second
                      [, equality_comparer $equalityComparer]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | [[sequence|Sequence]]  | The other sequence.  |
| $equalityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The equality comparer to use.  |

### $second

The other sequence.

### $equalityComparer

The comparer that checks if two elements are the same.

```php
function (mixed $item1, mixed $item2) : bool;
```

#### $item1

An item from the current sequence.

#### $item2

An item from the second sequence.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5, 3, 9, 7, 5, 9, 3, 7);
$seq2 = Enumerable::fromValues(8, 3, 6, 4, 4.0, 9, 1, 0);

foreach ($seq1->union($seq2) as $item) {
    // [0] 5
    // [1] 3
    // [2] 9
    // [3] 7
    // [4] 8
    // [5] 6
    // [6] 4
    // [7] 1
    // [8] 0
}
```

### Custom comparer (lambda)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues('5', 3, 9, 7, 5, 9, 3, 7);
$seq2 = Enumerable::fromValues(8, 3, 6, 4, 4.0, 9, 1, 0);

foreach ($seq1->union($seq2, '($x, $y) => $x === $y') as $item) {
    // [0] '5'
    // [1] 3
    // [2] 9
    // [3] 7
    // [4] 5
    // [5] 8
    // [6] 6
    // [7] 4
    // [8] 4.0
    // [9] 1
    // [10] 0
}
```

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues('5', 3, 9, 7, 5, 9, 3, 7);
$seq2 = Enumerable::fromValues(8, 3, 6, 4, 4.0, 9, 1, 0);

foreach ($seq1->union($seq2, function($x, $y) {
                                 return $x === $y;
                             }) as $item) {
    // [0] '5'
    // [1] 3
    // [2] 9
    // [3] 7
    // [4] 5
    // [5] 8
    // [6] 6
    // [7] 4
    // [8] 4.0
    // [9] 1
    // [10] 0
}
```
