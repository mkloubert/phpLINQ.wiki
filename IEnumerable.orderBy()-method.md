# IEnumerable->orderBy($selector [, $comparerOrPreventKeys [, $preventKeys]]) method

Sorts the sequence in ascending order (s. [OrderBy()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.orderby%28v=vs.100%29.aspx)).

## Syntax

```php
public function orderBy(callable $selector
                        [, comparer$comparer = null
                        [, bool $preventKeys = false ]]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | [[callable|Callable]]  | The selector that provides the sort value.  |
| $comparer  | [[comparer|Comparer]]  | [OPTIONAL] The custom sort algorithm.  |

### $selector

Provides the sort value.

```php
function (mixed $item, IIndexedItemContext $ctx) : mixed;
```

#### $item

The current (original) item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

### $comparer

The sort algorithm / comparer or the value for `$preventKeys` if only 2 arguments are submitted and the value is a boolean.

## Result

The new ordered [[sequence|System.Linq.IOrderedEnumerable interface]].

## Examples

### Simple (lambda expression)

```php
$seq = Enumerable::fromValues(2, 3, 1);

$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderBy('$x => $x') as $key => $item) {
    // $key => 'a'; $item => 1
    // $key => 'b'; $item => 2
    // $key => 'c'; $item => 3
}
```

### Simple (closure)

```php
$seq = Enumerable::fromValues(2, 3, 1);

$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderBy(function($x) {
                           return $x; 
                       }) as $key => $item) {
    // $key => 'a'; $item => 1
    // $key => 'b'; $item => 2
    // $key => 'c'; $item => 3
}
```

### Custom algorithm (lambda)

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderBy('$x => $x',
                       '($x, $y) => strcmp($y, $x)') as $key => $item) {
    // $key => 'c'; $item => '3'
    // $key => 'b'; $item => '2'
    // $key => 'a'; $item => '1'
}
```

### Custom algorithm (closure)

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderBy(true,  // indicates to use the item itself
                              // as sort value  
                       function ($x, $y) {
                           return strcmp($y, $x);
                       }) as $key => $item) {
    // $key => 'c'; $item => '3'
    // $key => 'b'; $item => '2'
    // $key => 'a'; $item => '1'
}
```
