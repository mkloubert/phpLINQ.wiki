# IEnumerable->where($predicate) method

Filters the elements of that sequence (s. [Where()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.where%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable where(callable $predicate);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | callable  | The condition to use.  |

## Result

The new filtered sequence.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromArray(array(1, 2, 3, 4, 5, 6, 8));

foreach ($seq->where(function($i) {
                         return ($i % 2) == 0;
                     }) as $item) {
    
    // [0] 2
    // [1] 4
    // [2] 6
    // [3] 8
}
```