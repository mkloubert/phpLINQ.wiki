# IEnumerable->reverse([$preventKeys]) method

Reverses the order of the sequence (s. [Reverse()](https://msdn.microsoft.com/en-us/library/vstudio/bb358497%28v=vs.100%29.aspx)).

## Syntax

```php
public function reverse() : IOrderedEnumerable;
```

## Result

The new [[sequence|System.Linq.IOrderedEnumerable interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->reverse(true) as $key => $item) {
    // $key => 'a'; $item => 1
    // $key => 'c'; $item => 3
    // $key => 'b'; $item => 2
}
```

