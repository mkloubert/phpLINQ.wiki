# IEnumerable->average($defValue) method

Computes the average of that sequence. (s. [Average()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.average%28v=vs.90%29.aspx)).

## Syntax

```php
public mixed average([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

## Result

The average of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3, 4, 5, 6);
$seq2 = Enumerable::createEmpty();

// 12
$a1 = $seq1->average();

// 'TM', because sequence is empty
$a2 = $seq2->average('TM');
```