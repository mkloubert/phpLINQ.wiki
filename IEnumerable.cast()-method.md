# IEnumerable->cast($type) method

Casts all elements of the sequence to a new type (s. [Cast()](https://msdn.microsoft.com/en-us/library/vstudio/bb341406%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable cast(string $type);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $type  | string  | The name of the target type.  |

## Result

The new sequence with casted items.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(1, 2, 3);

foreach ($seq->cast('string') as $item) {
    // [0] '1'
    // [1] '2'
    // [2] '3'
}
```