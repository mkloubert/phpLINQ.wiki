# IEnumerable->select($selector) method

Projects each element of that sequence to a new value (s. [Select()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.select%28v=vs.100%29.aspx)).

## Syntax

```php
public function select(callable $selector) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $selector  | [[callable|Callable]]  | The selector that transforms the current element.  |


### $selector

A callable that transforms the current element to a new one.

```php
function (mixed $item,
          IIndexedItemContext $ctx) : mixed;
```

#### $item

The current item.

#### $ctx

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item`.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Lambda expression

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(239, 59.79, null);

// convert items to strings
foreach ($seq->select('$x => (string)$x') as $item) {
    // [0] '239'
    // [1] '59.79'
    // [2] ''
}
```

### Closure

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(239, 59.79, null);

// convert items to strings
foreach ($seq->select(function($x) {
                          return (string)$x;
                      }) as $item) {
    // [0] '239'
    // [1] '59.79'
    // [2] ''
}
```