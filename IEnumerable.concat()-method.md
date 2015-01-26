# IEnumerable->concat($other) method

Concatenates that sequence with another (s. [Concat(TSource)](https://msdn.microsoft.com/en-us/library/bb302894%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable concat(mixed $other);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $other  | Traversable\|array  | The other sequence.  |

## Result

The concatenated sequence.

## Examples
```php
use \System\Linq;

$seq1 = Enumerable::fromArray(array(5979, 'TM', null));
$seq2 = Enumerable::fromArray("MK", 23979);

foreach ($seq1->concat($seq2) as $item) {
    // [0] 5979
    // [1] 'TM'
    // [2] (null)
    // [3] "MK"
    // [4] 23979
}
```