# IEnumerable->skipWhile($predicate) method

Bypasses elements in that sequence as long as a specified condition is true and then returns the remaining elements (s. [SkipWhile()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.skipwhile%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable skipWhile(callable $predicate);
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

$seq = Enumerable::fromValues(239, 5979, 22);

$predicate = function($item) {
    return $item == 239; 
};

foreach ($seq->skipWhile($predicate) as $item) {
    // [0] 5979
    // [1] 22
}
```