# IEnumerable->takeWhile($predicate) method

Takes elements in that sequence as long as a specified condition is true (s. [TakeWhile()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.takewhile%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable takeWhile(callable $predicate);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | callable  | The condition to use.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromArray(array(239, 5979, 22));

$predicate = function($item) {
    return $item != 22; 
};

foreach ($seq->takeWhile($predicate) as $item) {
    // [0] 239
    // [1] 5979
}
```