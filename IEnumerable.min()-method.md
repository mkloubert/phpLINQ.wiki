# IEnumerable->min([ $defValue [, $comparer ]]) method

Gets the minimum value of that sequence (s. [Min()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.min%28v=vs.100%29.aspx)).

## Syntax

```php
public function min([ mixed $defValue = null
                    [, callable $comparer = null ]]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty.  |
| $comparer  | [[callable|Callable]]  | [OPTIONAL] The custom comparer to use.  |

### $defValue

Is returned if sequence is empty.

### $comparer

The custom comparer.

```php
function (mixed $item1, mixed $item2) : int;
```

#### $item1

One item from that sequence that should be compared with `$item2`.

#### $item2

Another item from that sequence that should be compared with `$item1`.

## Result

The minimum value of the sequence or the default value.

## Examples

### Default

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(239, 5979, 1);
$seq2 = Enumerable::create();

// 1
$a1 = $seq1->min('TM');

// 'TM', because no element found
$a2 = $seq2->min('TM');
```

### Custom comparer (lambda expression)

```php
use \System\Linq;

class MyComparableClass {
    public $SortValue;

    public function __construct($sortVal) {
        $this->SortValue = $sortVal;
    }
}

$seq1 = Enumerable::fromValues(new MyComparableClass(239),
                               new MyComparableClass(1),
                               new MyComparableClass(5979));
$seq2 = Enumerable::create();

$comparer = '($x, $y) => $x->SortValue - $y->SortValue';

// instance of MyComparableClass
// with $a1->SortValue = 1
$a1 = $seq1->min('TM', $comparer);

// 'TM', because no element found
$a2 = $seq2->min('TM', $comparer);
```

### Custom comparer (closure)

```php
use \System\Linq;

class MyComparableClass {
    public $SortValue;

    public function __construct($sortVal) {
        $this->SortValue = $sortVal;
    }
}

$seq1 = Enumerable::fromValues(new MyComparableClass(239),
                               new MyComparableClass(1),
                               new MyComparableClass(5979));
$seq2 = Enumerable::create();

$comparer = function(MyComparableClass $x, MyComparableClass $y) {
                return $x->SortValue - $y->SortValue;
            };

// instance of MyComparableClass
// with $a1->SortValue = 1
$a1 = $seq1->min('TM', $comparer);

// 'TM', because no element found
$a2 = $seq2->min('TM', $comparer);
```
