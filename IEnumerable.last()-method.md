# IEnumerable->last([$predicate]) method

Returns the last (matching) element of the sequence (s. [Last()](https://msdn.microsoft.com/en-us/library/vstudio/Bb358775%28v=VS.100%29.aspx)).

Throws an exception if no element was found.

## Syntax

```php
public function last([ predicate $predicate = null ]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $predicate  | [[predicate|Predicate]]  | [OPTIONAL] The custom predciate to use.  |

### $predicate

The custom predciate to use.

## Result

The last value of the sequence.

## Examples

### Default

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(5979, 'TM', 7.7);
$seq2 = Enumerable::fromValues();

// 7.7
$a1 = $seq1->last();

try {
    $a2 = $seq2->last();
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

$seq1 = Enumerable::fromValues(5979, 'TM', 5979.0, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = '$x => $x == 5979';

// 5979.0
$a1 = $seq1->last($predicate);

try {
    $a2 = $seq2->last($predicate);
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

$seq1 = Enumerable::fromValues(5979, 'TM', 5979.0, 66.6);
$seq2 = Enumerable::fromValues();

$predicate = function($x) {
                 return $x == 5979;
             };

// 5979.0
$a1 = $seq1->last($predicate);

try {
    $a2 = $seq2->last($predicate);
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