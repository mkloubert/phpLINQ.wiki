# IEnumerable->intersect($second [, $comparer]) method

Produces the intersection between that sequence and another (s. [Intersect()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.intersect%28v=vs.110%29.aspx)).

## Syntax

```php
public IEnumerable intersect(Traversable $second [, callable $comparer]);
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

$seq1 = Enumerable::fromValues(1, 2, 3, 4, 5);
$seq2 = Enumerable::fromValues(4, 1);

foreach ($seq1->intersect($seq2) as $item) {
    // [0] 1
    // [1] 4
}
```