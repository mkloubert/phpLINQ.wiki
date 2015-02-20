# IEnumerable->sequenceEqual($second [, $comparer]) method

Checks if the items of that sequence are all equal with the items of another one (s. [SequenceEqual()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.sequenceequal%28v=vs.100%29.aspx)).

## Syntax

```php
public bool sequenceEqual(Traversable $second [, callable $comparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | Traversable  | The other sequence.  |
| $comparer  | callable  | [OPTIONAL] The custom item comparer to use.  |

## Result

`TRUE` if sequences and its contents are equal; otherwise `FALSE`.

## Examples

### Default comparison

```php
use \System\Linq;

$seq1_L = Enumerable::fromValues(1, 2, 3);
$seq1_R = Enumerable::fromValues(1, 2, 3);

$seq2_L = Enumerable::fromValues(1, 2, 3);
$seq2_R = Enumerable::fromValues(1, 2);

$seq3_L = Enumerable::fromValues(1, 2, 3);
$seq3_R = Enumerable::fromValues('1', '2', '3');

$seq4_L = Enumerable::fromValues(1, 2, 3);
$seq4_R = Enumerable::fromValues(2, 1, 3);

// (true)
$a1 = $seq1_L->sequenceEqual($seq1_R);
// (false)
$a2 = $seq2_L->sequenceEqual($seq2_R);
// (true)
$a3 = $seq3_L->sequenceEqual($seq3_R);
// (false)
$a4 = $seq4_L->sequenceEqual($seq4_R);
```

### Custom comparer

```php
use \System\Linq;

$comparer = function($x, $y) {
    return floatval($x) ==
           (floatval($y) / 10.0);
};

$seq1_L = Enumerable::fromValues(1, 2, 3);
$seq1_R = Enumerable::fromValues(10, 20, 30);

$seq2_L = Enumerable::fromValues(1, 2, 3);
$seq2_R = Enumerable::fromValues(10, 20);

$seq3_L = Enumerable::fromValues(1, 2, 3);
$seq3_R = Enumerable::fromValues('10', '20', '30');

$seq4_L = Enumerable::fromValues(1, 2, 3);
$seq4_R = Enumerable::fromValues(20, 10, 30);

// (true)
$a1 = $seq1_L->sequenceEqual($seq1_R, $comparer);
// (false)
$a2 = $seq2_L->sequenceEqual($seq2_R, $comparer);
// (true)
$a3 = $seq3_L->sequenceEqual($seq3_R, $comparer);
// (false)
$a4 = $seq4_L->sequenceEqual($seq4_R, $comparer);
```
