# IEnumerable->distinct([$comparer]) method

Returns a distincted version of that sequence (s. [Distinct()](https://msdn.microsoft.com/en-us/library/vstudio/bb299233%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed distinct([callable $comparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $comparer  | callable  | [OPTIONAL] The item comparer to use.  |

## Result

The distinct sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 1, 3, 5, 4, 5);
$seq2 = Enumerable::fromValues(11, '11', 22, 33, 44, 55);

// 1, 2, 3, 5, 4
$res1 = $seq1->distinct();
// 11, '11'
$res2 = $seq2->distinct(function($x, $y) {
                            return gettype($x) == gettype($y);
                        });
```