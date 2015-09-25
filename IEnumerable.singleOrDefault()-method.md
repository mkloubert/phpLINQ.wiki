# IEnumerable->singleOrDefault([$predicateOrDefaultValue [, $defValue]]) method

Returns the one and only element of the sequence, or a default value if no element was found (s. [SingleOrDefault()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.singleordefault%28v=vs.100%29.aspx)).

An exception is thrown, if more than one element was found.

## Syntax

```php
public function singleOrDefault([mixed $predicateOrDefaultValue = null
                                [, mixed $defValue = null ]]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicateOrDefaultValue  | [[callable|Callable]]\|mixed  | [OPTIONAL] If only one argument is passed and that value is NOT callable, it is used as default value; otherwise it is used as condition to find the value. DEFAULT value is `NULL`  |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty. DEFAULT value is `NULL`.  |

### $predicateOrDefaultValue

If that value is a callable, it has to have the following structure:

```php
function (mixed $item, IIndexedItemContext $ctx) : bool;
```

#### $item

The current item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

### $defValue

The value to return if sequence is empty.

## Result

The one and only value of the sequence or the default value.

## Examples

### Default

```php
use \System\Collections\EnumerableException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(11);
$seq2 = Enumerable::fromValues();
$seq3 = Enumerable::fromValues(1, 2);

// 11
$val1 = $seq1->singleOrDefault();
// (null)
$val2 = $seq2->singleOrDefault();

try {
    $val3 = $seq3->singleOrDefault();
}
catch (EnumerableException $ex) {
    // the code should be go here
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) && 
       ($thrownEx instanceof EnumerableException);
// (false)
$is2 = isset($val3);
```

### Custom default value

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(11);
$seq2 = Enumerable::fromValues();

// 11
$val1 = $seq1->singleOrDefault(false);
// (false)
$val2 = $seq2->singleOrDefault(false);
```

### Predicate (lambda)

```php
use \System\Collections\EnumerableException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(11);
$seq2 = Enumerable::fromValues(10, 11);
$seq3 = Enumerable::fromValues(9, 10, 11);

$comparer = '$x => $x < 11';

// (null)
$val1 = $seq1->singleOrDefault($comparer);
// 10
$val2 = $seq2->singleOrDefault($comparer);

try {
    $val3 = $seq3->singleOrDefault($comparer);
}
catch (EnumerableException $ex) {
    // the code should be go here
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) && 
       ($thrownEx instanceof EnumerableException);
// (false)
$is2 = isset($val3);
```

### Predicate (closure)

```php
use \System\Collections\EnumerableException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(11);
$seq2 = Enumerable::fromValues(10, 11);
$seq3 = Enumerable::fromValues(9, 10, 11);

$comparer = function ($x) {
                return $x < 11;
            };

// (null)
$val1 = $seq1->singleOrDefault($comparer);
// 10
$val2 = $seq2->singleOrDefault($comparer);

try {
    $val3 = $seq3->singleOrDefault($comparer);
}
catch (EnumerableException $ex) {
    // the code should be go here
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) && 
       ($thrownEx instanceof EnumerableException);
// (false)
$is2 = isset($val3);
```
