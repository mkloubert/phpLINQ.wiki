# IEnumerable->except($second [, $comparer]) method

Produces the set difference between that sequence and another (s. [Except()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.except%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable except(Traversable $second [, callable $comparer]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $second  | Traversable\|array  | The items to exclude.  |
| $comparer  | callable  | [OPTIONAL] The item comparer to use.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(1, 2, 3, 4, 5);
$exc = Enumerable::fromValues(4, 1);

foreach ($seq->except($exc) as $item) {
    // [0] 2
    // [1] 3
    // [2] 4
}
```