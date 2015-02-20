# IEnumerable->zip($second, $selector) method

Applies a specified function to the corresponding elements of that sequence and another, producing a sequence of the results (s. [Zip()](https://msdn.microsoft.com/en-us/library/dd267698%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable zip(Traversable $second, callable $selector);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | Traversable\|array  | The other sequence.  |
| $selector  | callable  | The selector for the combined result items of the elements of the two sequences.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3, 4);
$seq2 = Enumerable::fromValues('one', 'two', 'three');

$zipped = $seq1->zip($seq2, function($x, $y) {
                                return sprintf('%s %s',
                                               $x, $y);
    	                    });

foreach ($zipped as $item) {
    // [0] '1 one'
    // [1] '2 two'
    // [2] '3 three'
}
```