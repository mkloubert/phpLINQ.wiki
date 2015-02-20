# IEnumerable->elementAtOrDefault($index [, $defValue]) method

Returns a value at a specific position or a default value if not found (s. [ElementAtOrDefault()](https://msdn.microsoft.com/en-us/library/vstudio/bb494386%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed elementAtOrDefault(int $index [, mixed $defValue]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $index  | Integer  | The zero-based index.  |
| $defValue  | mixed  | [OPTIONAL] The value to return if element was not found. DEFAULT value is `NULL`.  |

## Result

The value / default value.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(1, 2, 3);
$seq2 = Enumerable::createEmpty();

// 2
$res1 = $seq1->elementAtOrDefault(1, 'TM');

// 'TM'
$res2 = $seq1->reset()
             ->elementAtOrDefault(3, 'TM');

// 'MK'
$res3 = $seq2->reset()
             ->elementAtOrDefault(0, 'MK');
```