# IEnumerable->elementAt($index) method

Returns a value at a specific position (s. [ElementAt()](https://msdn.microsoft.com/en-us/library/bb299233%28v=vs.110%29.aspx)).

Throws an exception if element was not found.

## Syntax

```php
public function elementAt(int $index) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $index  | [int](http://php.net/manual/en/language.types.integer.php)  | The zero-based index.  |

### $index

The zero based index.

## Result

The value / default value.

## Examples

### In range

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3);

// 2
$res = $seq->elementAt(1);
```

### Empty

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues();

// 'TM'
try {
    $res = $seq->elementAt(1);
}
catch (ElementNotFoundException $ex) {
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) &&
       ($thrownEx instanceof ElementNotFoundException);
// (false)
$is2 = isset($res);
```

### Out of range

```php
use \System\Collections\ElementNotFoundException;
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 3);

// 'TM'
try {
    $res = $seq->elementAt(3);
}
catch (ElementNotFoundException $ex) {
    $thrownEx = $ex;
}

// (true)
$is1 = isset($thrownEx) &&
       ($thrownEx instanceof ElementNotFoundException);
// (false)
$is2 = isset($res);
```
