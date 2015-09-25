# IEnumerable->orderByDescending($selector [, $comparerOrPreventKeys [, $preventKeys]]) method

Sorts the sequence in descending order (s. [OrderByDescending()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.orderbydescending%28v=vs.100%29.aspx)).

## Syntax

```php
public function orderByDescending(callable $selector
                                  [, callable|bool $comparerOrPreventKeys = null
                                  [, bool $preventKeys = false ]]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | [[callable|Callable]]  | The selector that provides the sort value.  |
| $comparerOrPreventKeys  | [[callable|Callable]]\|[bool](http://php.net/manual/en/language.types.boolean.php)  | [OPTIONAL] The custom sort algorithm. If only 2 arguments are submitted and $comparerOrPreventKeys is a boolean, it is handled as value for $preventKeys and is set to default.  |
| $preventKeys  | [bool](http://php.net/manual/en/language.types.boolean.php)  | [OPTIONAL] Prevent original keys or not.  |

### $selector

Provides the sort value.

```php
function (mixed $item, IIndexedItemContext $ctx) : mixed;
```

#### $item

The current (original) item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

### $comparerOrPreventKeys

The sort algorithm / comparer.

If that value is a [[callable|Callable]], it has the following structure

```php
function (mixed $item1, mixed $item2) : int;
```

#### $item1

One transformed item (by selector) from that sequence that should be compared with `$item2`.

#### $item2

Another transformed item (by selector) from that sequence that should be compared with `$item1`.

### $preventKeys

`TRUE` if prevent original keys; otherwise `FALSE`

## Result

The new ordered [[sequence|System.Linq.IOrderedEnumerable interface]].

## Examples

### Simple (lambda expression)

```php
$seq = Enumerable::fromValues(2, 3, 1);

$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending('$x => $x') as $key => $item) {
    // $key => 0; $item => 3
    // $key => 1; $item => 2
    // $key => 2; $item => 1
}
```

### Simple (closure)

```php
$seq = Enumerable::fromValues(2, 3, 1);

$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending(function($x) {
                                     return $x; 
                                 }) as $key => $item) {
    // $key => 0; $item => 3
    // $key => 1; $item => 2
    // $key => 2; $item => 1
}
```

### Custom algorithm (lambda)

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending('$x => $x',
                                 '($x, $y) => strcmp($y, $x)') as $key => $item) {
    // $key => 0; $item => '1'
    // $key => 1; $item => '2'
    // $key => 2; $item => '3'
}
```

### Custom algorithm (closure)

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending(true,  // indicates to use the item itself
                                        // as sort value  
                                 function ($x, $y) {
                                     return strcmp($y, $x);
                                 }) as $key => $item) {
    // $key => 0; $item => '1'
    // $key => 1; $item => '2'
    // $key => 2; $item => '3'
}
```

### Prevent keys

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending('$x => $x', true) as $key => $item) {
    // $key => 'c'; $item => '3'
    // $key => 'b'; $item => '2'
    // $key => 'a'; $item => '1'
}
```

### Prevent keys (custom algorithm)

```php
$seq = Enumerable::create(['b' => 2, 'c' => 3, 'a' => 1]);

foreach ($seq->orderByDescending('$x => $x',
                                 '($x, $y) => strcmp($y, $x)',
                                 true) as $key => $item) {
    // $key => 'a'; $item => '1'
    // $key => 'b'; $item => '2'
    // $key => 'c'; $item => '3'
}
```

