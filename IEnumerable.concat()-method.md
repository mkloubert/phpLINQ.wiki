# IEnumerable->concat($...) method

Concatenates that sequence with another (s. [Concat(TSource)](https://msdn.microsoft.com/en-us/library/bb302894%28v=vs.100%29.aspx)).

## Syntax

```php
public function concat([sequence $seq1
                       [, sequence $... ]]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $...  | [[sequence|Sequence]]  | [OPTIONAL] The list of sequences.  |

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

```php
use \System\Linq\Enumerable;

$createGenerator = function() {
    yield 4.0;
};

$seq1 = Enumerable::create([5979, 'TM', false]);
$seq2 = ["MK"];
$seq3 = new ArrayIterator([23979]);
$seq4 = $createGenerator();
$seq5 = null;
$seq6 = 'YS';

foreach ($seq1->concat($seq2, $seq3, $seq4, $seq5, $seq6) as $item) {
    // [0] 5979
    // [1] 'TM'
    // [2] (false)
    // [3] "MK"
    // [4] 23979
    // [5] 4.0
    // [6] 'Y'
    // [7] 'S'
}
```