# IEnumerable->where($predicate) method

Filters the elements of that sequence (s. [Where()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.where%28v=vs.100%29.aspx)).

## Syntax

```php
public function where(callable $predicate) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | [[callable|Callable]]  | The condition to use.  |

### $predicate

The callable has the following structure:

```php
function (mixed $item, IIndexedItemContext $ctx) : bool;
```

#### $item

The current item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

## Result

The new filtered [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Lambda expression

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create([1, 2, 3, 4, 5, 6, 8]);

foreach ($seq->where('$i => ($i % 2) === 0') as $item) {
    // [0] 2
    // [1] 4
    // [2] 6
    // [3] 8
}
```

### Closure

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create([1, 2, 3, 4, 5, 6, 8]);

foreach ($seq->where(function($i) {
                         return ($i % 2) === 0;
                     }) as $item) {
    
    // [0] 2
    // [1] 4
    // [2] 6
    // [3] 8
}
```