# IEnumerable->defaultIfEmpty($...) method

Returns the elements of the sequence or a sequence with default values if the current sequence is empty (s. [DefaultIfEmpty()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.defaultifempty%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable defaultIfEmpty([mixed $val1 [, mixed $... ]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $...  | mixed  | [OPTIONAL] The list of default values.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3);
$seq2 = Enumerable::createEmpty();

// [1, 2, 3]
$a1 = $seq1->defaultIfEmpty('TM', 'MK')
           ->toArray();

// ['TM', 'MK']
$a2 = $seq2->defaultIfEmpty('TM', 'MK')
           ->toArray();
```