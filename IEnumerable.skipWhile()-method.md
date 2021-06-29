# IEnumerable->skipWhile($predicate) method

Bypasses elements in that sequence as long as a specified condition is true and then returns the remaining elements (s. [SkipWhile()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.skipwhile%28v=vs.100%29.aspx)).

## Syntax

```php
public function skipWhile(predicate $predicate) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | [[predicate\|Predicate]]  | The condition to use.  |

### $predicate

The condition to use.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Lambda expression

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(239, 5979, 22);

foreach ($seq->skipWhile('$x => $x == 239') as $item) {
    // [0] 5979
    // [1] 22
}
```

### Closure

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(239, 5979, 22);

foreach ($seq->skipWhile(function ($x) {
                             return $x == 239; 
                         }) as $item) {
    // [0] 5979
    // [1] 22
}
```
