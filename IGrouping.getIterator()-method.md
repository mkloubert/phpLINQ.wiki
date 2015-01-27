# IGrouping->getIterator() method

Gets the sequence with the elements of that group.

This is useful to get a sequence with LINQ support (IEnumerable).

## Syntax

```php
public IEnumerable getIterator();
```

## Result

The sequence with the elements of that group.

## Examples

```php
use \System\Linq;

$seq = Enumerable::range(0, 100);

// group in ten sections (0 to 10)
$groups = $seq->groupBy(function($item) {
                            return $item % 10;
                        });

// enumerate groups
foreach ($groups as $grp) {
    // with getIterator() we get an
    // IEnumerable compatible sequence
    // with LINQ support
    $linqSeq = $grp->getIterator();
}
```