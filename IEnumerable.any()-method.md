# IEnumerable->any($predicate) method

Determines whether any element of the sequence exists or satisfies a condition. (s. [Any](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.any%28v=vs.100%29.aspx)).

## Syntax

```php
public function any([ callable $predicate = null ]) : bool;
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

`TRUE` if condition is satisfied / at least one element exists; otherwise `FALSE`.

## Examples

### Lambda expressions

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979, 'TM', null, "MK", 23979);
$seq2 = Enumerable::fromValues();
$seq3 = Enumerable::fromValues(1, 2, 3);

// (true), because 3rd element is (null)
$a1 = $seq1->any('$x => null === $x');

// (false), because sequence contains no elements
$a2 = $seq2->any();

// (true), because sequence contains that least one element
$a3 = $seq3->any();
```

### Closures

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(null, 5979, 'TM', "MK", 23979);
$seq2 = Enumerable::fromValues();
$seq3 = Enumerable::fromValues(1, 2, 3);

// (true), because 2nd element is NOT (null)
$a1 = $seq1->any(function ($x) {
                    return $x !== null;
                 });

// (false), because sequence contains no elements
$a2 = $seq2->any();

// (true), because sequence contains that least one element
$a3 = $seq3->any();
```