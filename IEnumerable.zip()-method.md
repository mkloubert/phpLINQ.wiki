# IEnumerable->zip($second, $selector) method

Applies a specified function to the corresponding elements of that sequence and another, producing a sequence of the results (s. [Zip()](https://msdn.microsoft.com/en-us/library/dd267698%28v=vs.100%29.aspx)).

## Syntax

```php
public function zip(sequence $second,
                    callable $selector) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | [[sequence|Sequence]]  | The other sequence.  |
| $selector  | [[callable|Callable]]  | The selector for the combined result items of the elements of the two sequences.  |

### $second

The second sequence.

### $selector

The selector that produces the "zipped" items.

```php
function (mixed $item1,
          mixed $item2,
          IIndexedItemContext $ctx1,
          IIndexedItemContext $ctx2) : mixed;
```

#### $item1

The current element from that sequence.

#### $item2

The corresponding element from the second sequence.

#### $ctx1

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item1`.

#### $ctx2

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item2`.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

## Lambda expression

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3, 4);
$seq2 = Enumerable::fromValues('one', 'two', 'three');

$zipped = $seq1->zip($seq2, '($x, $y) => sprintf("%s %s", $x, $y)');

foreach ($zipped as $item) {
    // [0] '1 one'
    // [1] '2 two'
    // [2] '3 three'
}
```

### Closure

```php
use \System\Linq\Enumerable;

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