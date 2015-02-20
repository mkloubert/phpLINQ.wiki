# IEnumerable->union($second [, $comparer]) method

Produces the set union of that sequence and another (s. [Union()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.union%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable union(Traversable $second [, callable $comparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | Traversable\|array  | The other sequence.  |
| $comparer  | callable  | [OPTIONAL] The item comparer to use.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(5, 3, 9, 7, 5, 9, 3, 7);
$seq2 = Enumerable::fromValues(8, 3, 6, 4, 4, 9, 1, 0);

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