# IEnumerable->sum($defValue) method

Calculates the sum of all elements of that sequence (s. [Sum()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.sum%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed sum([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

## Result

The sum or the default value.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(1, 20, 300);

// 321
$s = $seq->sum();
```