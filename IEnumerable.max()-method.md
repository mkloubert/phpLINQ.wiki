# IEnumerable->max($defValue) method

Gets the maximum value of that sequence (s. [Max()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.max%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed max([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

## Result

The maximum value of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(239, 5979, 1);
$seq2 = Enumerable::createEmpty();

// 5979
$a1 = $seq1->max();

// 666, because no element found
$a2 = $seq2->max(666);
```