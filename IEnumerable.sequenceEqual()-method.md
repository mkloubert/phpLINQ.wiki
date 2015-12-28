# IEnumerable->sequenceEqual($second [, $equalityComparer [, $keyEqualityComparer]]) method

Checks if the items of that sequence are all equal with the items of another one (s. [SequenceEqual()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.sequenceequal%28v=vs.100%29.aspx)).

## Syntax

```php
public function sequenceEqual(sequence $second
                              [, equality_comparer $equalityComparer = null
                              [, equality_comparer $keyEqualityComparer = null ]]) : bool;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | [[sequence|Sequence]]  | The other sequence.  |
| $equalityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The equality comparer to use.  |
| $keyEqualityComparer  | [[equality_comparer|Key equality comparer]]  | [OPTIONAL] The equality comparer for the keys to use.  |

### $second

The other sequence.

### $equalityComparer

The comparer that checks if two elements are the same.

### $keyEqualityComparer

The comparer that checks if the keys of two elements are the same.

If that value is `NULL`, the keys will NOT be compared.

## Result

`TRUE` if sequences and its contents are equal; otherwise `FALSE`.

## Examples

### Default comparison

```php
use \System\Linq\Enumerable;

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

### Custom comparer (lambda)

```php
use \System\Linq\Enumerable;

$comparer = '($x, $y) => (float)$x == ((float)$y / 10.0)';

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

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$comparer = function($x, $y) {
                return (float)$x == ((float)$y / 10.0);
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