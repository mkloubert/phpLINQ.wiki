# IEnumerable->toList([$equalityComparer [, $itemValidator]]) method

Converts that sequence to a list (s. [ToList()](https://msdn.microsoft.com/en-us/library/bb342261%28v=vs.110%29.aspx)).

## Syntax

```php
public function toList([ equality_comparer $equalityComparer = null 
                       [, value_validator $itemValidator = null ]]) : IList;
```

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $equalityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The custom equality comparer to use.  |
| $itemValidator  | [[value_validator|Value validator]]  | [OPTIONAL] The custom item validator to use.  |

### $equalityComparer

The custom equality comparer for the items of the list.

### $itemValidator

The custom validator for the items of the list.

## Result

The new [[list|System.Collections.IList interface]].

## Examples

### Default

```php
use \System\Linq\Enumerable;

$list = Enumerable::create([1, '2', 3.4, null, 6.5, false])
                  ->toList();

foreach ($list as $key => $item) {
    // [0] $key = 0; $item = 1
    // [1] $key = 1; $item = '2'
    // [2] $key = 2; $item = 3.4
    // [3] $key = 3; $item = null
    // [4] $key = 4; $item = 6.5
    // [5] $key = 5; $item = (false)
}

// (true)
$is0 = isset($list[0]);
// (true)
$ie0 = 1 === $list[0];

$list->remove(1);
foreach ($list->reset() as $key => $item) {
    // [0] $key = 0; $item = '2'
    // [1] $key = 1; $item = 3.4
    // [2] $key = 2; $item = null
    // [3] $key = 3; $item = 6.5
    // [4] $key = 4; $item = (false)
}

$list->insert(2, 'one');
foreach ($list->reset() as $key => $item) {
    // [0] $key = 0; $item = '2'
    // [1] $key = 1; $item = 3.4
    // [2] $key = 2; $item = 'one'
    // [3] $key = 3; $item = null
    // [4] $key = 4; $item = 6.5
    // [5] $key = 5; $item = (false)
}

$list->clear();

$list->add('hello');
foreach ($list->reset() as $key => $item) {
    // [0] $key = 0; $item = 'hello'
}
```

### With equality comparer (lambda expression)

```php
use \System\Linq\Enumerable;

$list = Enumerable::create([1, '2', 3.4])
                  ->toList('($x, $y) => $x === $y');

// 1
$io0 = $list->indexOf('2');
// -1
$io1 = $list->indexOf(2);

// (false)
$ci0 = $list->containsItem('1');
// (true)
$ci1 = $list->containsItem(1);
```

### With equality comparer (closure)

```php
use \System\Linq\Enumerable;

$list = Enumerable::create([1, '2', 3.4])
                  ->toList(function($x, $y) {
                               return $x === $y;
                           });

// 2
$io0 = $list->indexOf(3.4);
// -1
$io1 = $list->indexOf('3.4');

// (false)
$ci0 = $list->containsItem(2);
// (true)
$ci1 = $list->containsItem('2');
```



