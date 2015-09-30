# IEnumerable->distinct([$equalityComparer]) method

Returns a distincted version of that sequence (s. [Distinct()](https://msdn.microsoft.com/en-us/library/vstudio/bb299233%28v=vs.100%29.aspx)).

## Syntax

```php
public function distinct([ equality_comparer $equalityComparer = null ]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $equalityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The item comparer to use.  |

### $equalityComparer

Compare two elements if they are the same.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(1, 2, 1, 3, 5, 4, 5);

// 1, 2, 3, 5, 4
$res = $seq->distinct();
```

### Custom comparer (lambda expression)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(11, '11', 22, 33, 44, 55);

// 11, '11', 22, 33, 44, 55
$res = $seq->distinct('($x, $y) => $x === $y');
```

### Custom comparer (closure)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues('111', 111, 222, 333, 444, 555);

// '111', 111, 222, 333, 444, 555
$res = $seq->distinct(function($x, $y) {
                          return $x === $y;
                      });
```
