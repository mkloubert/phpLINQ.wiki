# IEnumerable->max([ $defValue [, $comparer ]]) method

Gets the maximum value of that sequence (s. [Max()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.max%28v=vs.100%29.aspx)).

## Syntax

```php
public function max([ mixed $defValue = null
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

The maximum value of the sequence or the default value.

## Examples

### Default

```php
use \System\Linq;

$seq1 = Enumerable::fromValues(239, 5979, 1);
$seq2 = Enumerable::create();

// 5979
$a1 = $seq1->max('YS');

// 'YS', because no element found
$a2 = $seq2->max('YS');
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

$seq1 = Enumerable::fromValues(new MyComparableClass(5979),
                               new MyComparableClass(1),
                               new MyComparableClass(239));
$seq2 = Enumerable::create();

$comparer = '($x, $y) => $x->SortValue - $y->SortValue';

// instance of MyComparableClass
// with $a1->SortValue = 5979
$a1 = $seq1->max('PZ', $comparer);

// 'PZ', because no element found
$a2 = $seq2->max('PZ', $comparer);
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

$seq1 = Enumerable::fromValues(new MyComparableClass(5979),
                               new MyComparableClass(1),
                               new MyComparableClass(239));
$seq2 = Enumerable::create();

$comparer = function(MyComparableClass $x, MyComparableClass $y) {
                return $x->SortValue - $y->SortValue;
            };

// instance of MyComparableClass
// with $a1->SortValue = 5979
$a1 = $seq1->max('MK', $comparer);

// 'MK', because no element found
$a2 = $seq2->max('MK', $comparer);
```
