# IEnumerable->all($predicate) method

Determines whether all elements of the sequence satisfy a condition (s. [All(TSource)](https://msdn.microsoft.com/en-us/library/bb548541%28v=vs.100%29.aspx)).

## Syntax

```php
public bool all(callable $predicate);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | callable  | The condition to use.  |

## Result

`TRUE` if condition is satisfied; otherwise `FALSE`.

## Examples

```php
use \System\Linq;

$seq = Enumerable::fromValues(5979, 'TM', false, "MK", 23979);

// (false), because 3rd element is an empty value
$seq->reset();
$a1 = $seq->all(function($item) {
    return !empty($item);
});

// (true), because ALL values are not (null)
$seq->reset();
$a2 = $seq->all(function($item) {
    return !is_null($item);
});
```