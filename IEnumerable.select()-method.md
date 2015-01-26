# IEnumerable->select($selector) method

Projects each element of that sequence to a new value (s. [Select()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.select%28v=vs.100%29.aspx)).

## Syntax

```php
public IEnumerable select(callable $selector);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | callable  | The function that transforms the current element.  |

## Result

The new sequence.

## Examples

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(239, 5979, 1);

// convert items to strings
$seq2 = $seq1->select(function($item) {
                          return strval($item);
                      });
```