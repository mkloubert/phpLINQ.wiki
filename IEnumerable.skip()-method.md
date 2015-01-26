# IEnumerable->skip($count) method

Skips a number of elements (s. [Skip()](https://msdn.microsoft.com/en-us/library/bb358985%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable skip(int $count);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $count  | int  | The number of elements to skip.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromArray(array(239, 5979, 22));

foreach ($seq->skip(1) as $item) {
    // [0] 5979
    // [1] 22
}
```