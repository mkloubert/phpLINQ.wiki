# IEnumerable->lastOrDefault([$predicateOrDefaultValue [, $defValue]]) method

Returns the last element of the sequence, or a default value if no element wasfound (s. [LastOrDefault()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.lastordefault%28v=vs.100%29.aspx)).

## Syntax

```php
public mixed lastOrDefault([mixed $predicateOrDefaultValue [, mixed $defValue]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicateOrDefaultValue  | callable\|mixed  | [OPTIONAL] If only one argument is passed and that value is NOT callable, it is used as default value; otherwise it is used as condition to find the value. DEFAULT value is `NULL`  |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`.  |

## Result

The last value of the sequence or the default value.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(5979, 'TM', 7.7);

// 7.7
$seq->reset();
$a1 = $seq->lastOrDefault();

// 'TM', because 23979 does not exist
$seq->reset();
$a2 = $seq->lastOrDefault(function($item) {
                              return $item == 23979;
                          }, 'TM');
```