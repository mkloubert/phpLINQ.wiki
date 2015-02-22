# IEnumerable->toSet([$comparer]) method

Returns a new set of that sequence.

## Syntax

```php
public ISet toSet([callable $comparer = null]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $comparer  | callable  | [OPTIONAL] The custom item comparer to use.  |

## Result

The new set.

## Examples

### Default behavior

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3, 2);

$set = $seq->toSet();
        
foreach ($set as $item) {
    // [0] 1
    // [1] 2
    // [2] 3
}
```

### Custom comparer

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3, "2");

$set = $seq->toSet(function($x, $y) {
                       return $x === $y;
                   });
        
foreach ($set as $item) {
    // [0] 1
    // [1] 2
    // [2] 3
    // [3] '2'
}
```
