# IEnumerable->skip($count) method

Skips a number of elements (s. [Skip()](https://msdn.microsoft.com/en-us/library/bb358985%28v=vs.100%29.aspx)).

## Syntax

```php
public function skip(int $count) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $count  | [int](http://php.net/manual/en/language.types.integer.php)  | The number of elements to skip.  |

### $count

The number of elements to skip.

## Result

The current or new [[sequence|System.Collections.IEnumerable interface]].

## Examples

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create([239, 5979, 22]);

foreach ($seq->skip(1) as $item) {
    // [0] 5979
    // [1] 22
}
```