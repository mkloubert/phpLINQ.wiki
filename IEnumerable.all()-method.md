# IEnumerable->all($predicate) method

Determines whether all elements of the sequence satisfy a condition (s. [All(TSource)](https://msdn.microsoft.com/en-us/library/bb548541%28v=vs.100%29.aspx)).

## Syntax

```php
public function all(callable $predicate) : bool;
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

`TRUE` if condition is satisfied; otherwise `FALSE`.

Hint: Empty sequences will always return `TRUE`!

## Examples

### Lambda expressions

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(5979, 'TM', false, "MK", 23979);

// (false), because 3rd element is an empty value
$a1 = $seq->all('$x => !empty($x)');

// (true), because ALL values are not (null)
$seq->reset();
$a2 = $seq->all('$x => $x !== null');
```

### Closures

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(5979, 'TM', false, "MK", 23979);

// (false), because 3rd element is an empty value
$a1 = $seq->all(function($x) {
                    return !empty($x);
                });

// (true), because ALL values are not (null)
$seq->reset();
$a2 = $seq->all(function($x) {
                    return !is_null($x);
                });
```