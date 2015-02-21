# IEnumerable->toArray([$keySelector]) method

Converts that sequence to a new PHP array (s. [ToArray()](https://msdn.microsoft.com/en-us/library/bb298736%28v=vs.100%29.aspx)).

## Syntax

```php
public array toArray([callable $keySelector = null]);
```

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | callable  | [OPTIONAL] The custom key selector.  |

## Result

The new array.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(239, 5979, 1);

// [0] => 239
// [1] => 5979
// [2] => 1
$arr = $seq->toArray();

$a1 = is_array($arr);    // (true)
```