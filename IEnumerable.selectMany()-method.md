# IEnumerable->selectMany($selector) method

Projects each element (that have to be iterators or arrays) of that sequence to a new sequence and flattens the resulting sequences into one sequence (s. [SelectMany()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.selectmany%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable selectMany(callable $selector);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | callable  | The function that transforms the current element to an iterator or array.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3);

// convert items to strings
$seq2 = $seq1->selectMany(function($item) {
                              return array($item,
                                           $item * 10,
                                           $item * 100);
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