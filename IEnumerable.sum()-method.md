# IEnumerable->sum($defValue) method

Calculates the sum of all elements of that sequence (s. [Sum()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.sum%28v=vs.100%29.aspx)).

## Syntax

```php
public function sum([ mixed $defValue = null ]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`  |

### $defValue

The value to return if sequence is empty.

## Result

The sum or the default value.

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 20, 300);
$seq2 = Enumerable::fromValues();

// 321
$s1 = $seq1->sum();
// (null)
$s2 = $seq2->sum();
```

### Custom default value

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 20, 300);
$seq2 = Enumerable::fromValues();

// 321
$s1 = $seq1->sum(false);
// (false)
$s2 = $seq2->sum(false);
```