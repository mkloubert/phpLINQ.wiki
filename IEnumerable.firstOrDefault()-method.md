# IEnumerable->firstOrDefault([$predicateOrDefaultValue [, $defValue]]) method

Returns the first element of the sequence, or a default value if no element was found (s. [FirstOrDefault()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.firstordefault%28v=vs.100%29.aspx)).

## Syntax

```php
public function firstOrDefault([mixed $predicateOrDefaultValue
                               [, mixed $defValue]]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicateOrDefaultValue  | [[predicate|Predicate]]\|mixed  | [OPTIONAL] If only one argument is passed and that value is NOT callable, it is used as default value; otherwise it is used as condition to find the value. DEFAULT value is `NULL`  |
| $defValue  | mixed  | [OPTIONAL] The value to return if no matching element was found. DEFAULT value is `NULL`  |

### $predicateOrDefaultValue

If it is a callable, the predicate has the following structure:

```php
function (mixed $item, IIndexedItemContext $ctx) : bool;
```

#### $item

The current item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

### $defValue

Is returned if no element was found / sequence is empty.

## Result

The first value of the sequence or the default value.

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979, 'TM', 7.7);
$seq2 = Enumerable::fromValues();

// 5979
$a1 = $seq1->firstOrDefault();
// (false)
$a2 = $seq2->firstOrDefault(false);
```

### With predicate (lambda expression)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979.0, 'TM', 5979, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = '$x => $x == 5979';

// 5979.0
$a1 = $seq1->firstOrDefault($predicate);
// (false)
$a2 = $seq2->firstOrDefault($predicate, false);
```

### With predicate (closure)

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979.0, 'TM', 5979, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = function($x) {
                 return $x === 5979;
             };

// 5979
$a1 = $seq1->firstOrDefault($predicate);
// (false)
$a2 = $seq2->firstOrDefault($predicate, false);
```
