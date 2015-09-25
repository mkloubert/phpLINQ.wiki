# IEnumerable->count() method

Counts the elements of that sequence (s. [Count()](https://msdn.microsoft.com/en-us/library/system.linq.enumerable.count%28v=vs.100%29.aspx)).

## Syntax

```php
public function count() : int;
```

## Result

The number of elements.

## Examples

```php
use \System\Linq\Enumerable;

$seq = Enumerable::fromValues(5979, 'TM', null);

// 3
$a1 = $seq->count();

$seq->reset();

// other way to do this
$a2 = count($seq);
```