# IEnumerable->toDictionary([$keySelector [, $keyComparer]]) method

Converts that sequence to a new [hashtable / dictionary](https://msdn.microsoft.com/en-us/library/system.collections.idictionary%28v=vs.110%29.aspx) (s. [ToDictionary()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.todictionary%28v=vs.100%29.aspx)).

## Syntax

```php
public IDictionary toDictionary([callable $keySelector [, callable $keyComparer]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | callable  | [OPTIONAL] The optional key selector. DEFAULT value is `NULL`.  |
| $keyComparer  | callable  | [OPTIONAL] The optional key comparer. DEFAULT value is `NULL`.  |

## Result

The new dictionary.

## Examples

### Simple example

```php
use \System\Linq;

$seq = Enumerable::fromArray(array('a' => 239,
                                   'b' => 5979,
                                   'c' => 1));

// ['a'] => 239
// ['b'] => 5979
// ['c'] => 1
$dict = $seq->toDictionary();
```

### Key selector

```php
use \System\Linq;

$seq = Enumerable::fromArray(array('a' => 239,
                                   'b' => 5979,
                                   'c' => 1));

// ['a :: 239']  => 239
// ['b :: 5979'] => 5979
// ['c :: 1']    => 1
$dict = $seq->toDictionary(function($key, $item) {
                               return sprintf('%s :: %s',
                                              $key,
                                              $item);
                           });
```

### Key comparer

For the new dictionary you can define a custom key comparer function:

```php
use \System\Linq;

$seq = Enumerable::fromArray(array('a' => 239,
                                   'B' => 5979));

$dict = $seq->toDictionary(null,

                           // compares keys case-insensitive
                           // without whitespace at the beginning
                           // and the end
                           function($x, $y) {
                               return trim(strtolower($x)) ==
                                      trim(strtolower($y));
                           });
                           
// all are (true)
// because all will be mapped to 'a'
$a1 = isset($dict['a']);
$a2 = isset($dict['A']);
$a3 = isset($dict[' a  ']);
$a4 = isset($dict['  A  ']);

// all will return 5979
// because all will be mapped to 'B'
$b1 = $dict['b'];
$b2 = $dict['B'];
$b3 = $dict[' b'];
$b4 = $dict[' B  '];
```