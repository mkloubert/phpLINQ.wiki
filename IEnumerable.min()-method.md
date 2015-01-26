# IEnumerable->min($defValue) method

Gets the minimum value of that sequence (s. [Min()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.min%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed min([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

## Result

The minimum value of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(239, 5979, 1);
$seq2 = Enumerable::createEmpty();

// 1
$a1 = $seq1->min();

// 'TM', because no element found
$a2 = $seq2->min('TM');
```