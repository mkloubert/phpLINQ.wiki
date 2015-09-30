# IEnumerable->except($second [, $comparer]) method

Produces the difference between that sequence and another (s. [Except()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.except%28v=vs.100%29.aspx)).

## Syntax

```php
public function except(sequence $second
                       [, equality_comparer $equalityComparer = null ]) : IEnumerable;
```

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | [[sequence|Sequence]]  | The other sequence.  |
| $equalityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The item comparer to use.  |

### $second

The other sequence.

### $equalityComparer

The equality comparer that checks if two items of the sequences are the same.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3, 4, 5);
$exc = Enumerable::fromValues(4, 1);

foreach ($seq->except($exc) as $item) {
    // [0] 2
    // [1] 3
    // [2] 5
}
```

### Custom comparer (lambda expression)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3, 4.0, 5);
$exc = Enumerable::fromValues(4, 1);

foreach ($seq->except($exc, '($x, $y) => $x === $y') as $item) {
    // [0] 2
    // [1] 3
    // [2] 4.0
    // [3] 5
}
```

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3, 4.0, 5);
$exc = Enumerable::fromValues(4, 1);

foreach ($seq->except($exc, function($x, $y) {
                                return $x === $y; 
                            }) as $item) {
    // [0] 2
    // [1] 3
    // [2] 4.0
    // [3] 5
}
```
