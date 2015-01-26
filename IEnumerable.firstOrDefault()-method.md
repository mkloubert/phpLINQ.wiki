# IEnumerable->firstOrDefault([$predicateOrDefaultValue [, $defValue]]) method

Returns the first element of the sequence, or a default value if no element was found (s. [FirstOrDefault()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.firstordefault%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed firstOrDefault([mixed $predicateOrDefaultValue [, mixed $defValue]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicateOrDefaultValue  | callable\|mixed  | [OPTIONAL] If only one argument is passed and that value is NOT callable, it is used as default value; otherwise it is used as condition to find the value. DEFAULT value is `NULL`  |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`.  |

## Result

The first value of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromArray(array(5979, 'TM', null));

// 5979
$seq->reset();
$a1 = $seq->firstOrDefault();

// 666, because 'MK' does not exist
$seq->reset();
$a2 = $seq->firstOrDefault(function($item) {
                               return $item == 'MK';
                           }, 666);
```