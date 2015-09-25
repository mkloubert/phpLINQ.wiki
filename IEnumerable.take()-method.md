# IEnumerable->take($count) method

Takes a number of elements (s. [Take()](https://msdn.microsoft.com/en-us/library/bb503062%28v=vs.100%29.aspx)).

## Syntax

```php
public function take(int $count) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $count  | [int](http://php.net/manual/en/language.types.integer.php)  | The number of elements to take.  |

### $count 

The number of elements to take.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(239, 5979, 1);

foreach ($seq->take(2) as $item) {
    // [0] 239
    // [1] 5979
}
```