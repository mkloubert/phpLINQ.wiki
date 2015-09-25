# IEnumerable->toArray([$keySelector]) method

Converts that sequence to a new PHP array (s. [ToArray()](https://msdn.microsoft.com/en-us/library/bb298736%28v=vs.100%29.aspx)).

## Syntax

```php
public function toArray([ callable $keySelector = null ]) : array;
```

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | [[callable|Callable]]  | [OPTIONAL] The custom key selector.  |

### $keySelector

The callable that produces the key for an item.

```php
function (mixed $key, mixed $item, IIndexedItemContext $ctx);
```

#### $key

The original key of the current item.

#### $item

The current item.

#### $ctx

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item`.

## Result

The new [array](http://php.net/manual/en/language.types.array.php).

## Examples

### Default

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create(['a' => 239, 'b' => 5979, 'c' => 1]);

// [0] => 239
// [1] => 5979
// [2] => 1
$arr = $seq->toArray();

// (true)
$ia = is_array($arr);
```

### Custom key selector (lambda)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create(['a' => 239, 'b' => 5979, 'c' => 1]);

// ['A'] => 239
// ['B'] => 5979
// ['C'] => 1
$arr = $seq->toArray('$key => strtoupper($key)');
```

### Custom key selector (lambda)

```php
use \System\Linq\Enumerable;

$seq = Enumerable::create(['A' => 239, 'B' => 5979, 'C' => 1]);

// ['a'] => 239
// ['b'] => 5979
// ['c'] => 1
$arr = $seq->toArray(function ($key) {
                         return strtolower($key);
                     });
```
