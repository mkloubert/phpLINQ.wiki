# IGrouping->count() method

Counts the elements of that group.

## Syntax

```php
public int count();
```

## Result

The number of elements.

## Examples
```php
use \System\Linq;

$seq = Enumerable::range(0, 10);

// group in 3 sections (0 to 2)
$groups = $seq->groupBy(function($item) {
                            return $item % 3;
                        });

// enumerate groups
foreach ($groups as $grp) {
    // [0] 4
    // [1] 3
    // [2] 3
    $c = count($grp);
}
```