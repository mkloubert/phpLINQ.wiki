# IEnumerable->ofType($type) method

Filters all elements of the sequence with a specific type (s. [OfType()](https://msdn.microsoft.com/en-us/library/vstudio/bb360913%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable ofType(string $type);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $type  | string  | The name of the type / class.  |

## Result

The filtered sequence.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(1, null, '2', 3);

foreach ($seq->ofType('string') as $item) {
    // [0] '2'
}
```