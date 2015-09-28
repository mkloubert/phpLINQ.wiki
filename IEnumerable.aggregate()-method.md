# IEnumerable->aggregate($accumulator [, $defValue]) method

Applies an accumulator function over the sequence (s. [Aggregate()](https://msdn.microsoft.com/en-us/library/bb548651%28v=vs.110%29.aspx)).

## Syntax

```php
public function aggregate(callable $accumulator
                          [, $defValue = null ]) : mixed;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $accumulator  | [[callable|Callable]]  | An accumulator function to be invoked on each element.  |
| $defValue  | mixed  | [OPTIONAL] The value to return if sequence is empty.  |

### $accumulator

The accumulator has the following structure:

```php
function (mixed $currentResult,
          mixed $item,
          IIndexedItemContext $ctx) : mixed;
```

#### $currentResult

The current result for the method.

#### $item

The current item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

## Result

The final accumulator value.

## Examples

### Lambda expression

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3);
$seq2 = Enumerable::fromValues();
$seq3 = Enumerable::fromValues(1, 2, 3);

$accumulator = '($result, $x) => $result += $x';

// 6
$a1 = $seq1->aggregate($accumulator);
// (null)
$a2 = $seq2->aggregate($accumulator);
// 4, because sequences with one element will
// simply return the first element
$a3 = $seq3->aggregate($accumulator);
```

### Closure

```php
use \System\Linq\Enumerable;

$seq1 = Enumerable::fromValues(1, 2, 3, 4);
$seq2 = Enumerable::fromValues();

$accumulator = function($result, $x) {
                   return $result *= $x;
               };

// 24
$a1 = $seq1->aggregate($accumulator, false);
// (false)
$a2 = $seq2->aggregate($accumulator, false);
```

