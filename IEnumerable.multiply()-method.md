# IEnumerable->multiply($defValue) method

Multiplies all values of that sequence.

## Syntax

```php
public mixed multiply([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

## Result

The multiplication result or the default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3, 4, 5, 6);
$seq2 = Enumerable::createEmpty();

// 6! = 720
$a1 = $seq1->multiply();

// '1979-09-05', because sequence is empty
$a2 = $seq2->multiply('1979-09-05');
```