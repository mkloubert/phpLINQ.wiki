# Enumerable::repeat($val, $count) method

Generates a new sequence that contains one repeated value or object. (s. [Repeat()](https://msdn.microsoft.com/en-us/library/bb348899%28v=vs.100%29.aspx)).

## Syntax

```php
public static Enumerable repeat(mixed $val, int $count);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $val  | mixed  | The value to repeat.  |
| $count  | int  | The number of items.  |

## Result

The new instance.

## Examples

```php
use \System\Linq;

// 5979 instance of 'TM'
$seq = Enumerable::repeat('TM', 5979);
```