# IEnumerable->defaultIfEmpty([$defValue]) method

Returns the elements of the sequence or a sequence with a single default value if the current sequence is empty (s. [DefaultIfEmpty()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.defaultifempty%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable elementAtOrDefault([mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The item to return if sequence is empty. DEFAULT value is `NULL`.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3);
$seq2 = Enumerable::createEmpty();

// [1, 2, 3]
$a1 = $seq1->defaultIfEmpty('TM')
           ->toArray();

// ['TM']
$a2 = $seq2->defaultIfEmpty('TM')
           ->toArray();
```