# IEnumerable->first([$predicate]) method

Returns the first (matching) element of the sequence (s. [First()](https://msdn.microsoft.com/en-us/library/vstudio/Bb291976%28v=VS.100%29.aspx)).

Throws an exception if no element was found.

## Syntax

```php
public function first([ predicate $predicate = null ]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | [[predicate|Predicate]]  | [OPTIONAL] The custom predciate to use.  |

### $predicate

The predicate has the following structure:

```php
function (mixed $item, IIndexedItemContext $ctx) : bool;
```

## Result

The first (matching) value of the sequence.

## Examples

### Default

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979, 'TM', 7.7);
$seq2 = Enumerable::fromValues();

// 5979
$a1 = $seq1->first();

try {
    $a2 = $seq2->first();
}
catch (ElementNotFoundException $ex) {
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) &&
       ($thrownEx instanceof ElementNotFoundException);
// (false)
$is2 = isset($a2);
```

### With predicate (lambda expression)

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979.0, 'TM', 5979, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = '$x => $x == 5979';

// 5979.0
$a1 = $seq1->first();

try {
    $a2 = $seq2->first();
}
catch (ElementNotFoundException $ex) {
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) &&
       ($thrownEx instanceof ElementNotFoundException);
// (false)
$is2 = isset($a2);
```

### With predicate (closure)

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979.0, 'TM', 5979, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = function($x) {
                 return $x === 5979;
             };

// 5979
$a1 = $seq1->first();

try {
    $a2 = $seq2->first();
}
catch (ElementNotFoundException $ex) {
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) &&
       ($thrownEx instanceof ElementNotFoundException);
// (false)
$is2 = isset($a2);
```
