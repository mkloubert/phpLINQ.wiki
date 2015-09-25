# IEnumerable->contains($value [, $equalityComparer]) method

Determines whether the sequence contains a specified element (s. [Contains(TSource)](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.contains%28v=vs.100%29.aspx)).

## Syntax

```php
public function contains(mixed $item
                         [, callable $equalityComparer = null ]) : bool;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $item  | mixed  | The element to search for.  |
| $equalityComparer  | [[callable|Callable]]  | [OPTIONAL] The item comparer to use.  |

### $item

The element to search for.

### $equalityComparer

Compare two elements if they are the same.

```php
function (mixed $otherItem, mixed $item) : bool;
```

#### $otherItem

An item from that sequence that should be compared with `$item`.

#### $item

The element to search for what should be compared with `$otherItem`.

## Result

`TRUE` if element was found; otherwise `FALSE`.

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(5979, 'TM', null);

// (true)
$a1 = $seq->contains("TM");

// (false)
$a2 = $seq->reset()
          ->contains(23979);
```

### Custom comparer (lambda expression)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues('tm', 'MK');

// (true)
$a = $seq->contains("TM", '($x, $y) => 0 === strcasecmp($x, $y)');
```

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues('tm', 'MK');

// (true)
$a = $seq->contains("MK", function($x, $y) {
                              return 0 === strcasecmp($x, $y); 
                          });
```
