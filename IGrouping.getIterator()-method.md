# IGrouping->getIterator() method

Gets the sequence with the elements of that group.

## Syntax

```php
public IEnumerable getIterator();
```

## Result

The sequence with the elements of that group.

## Examples

### Simple example

```php
use \System\Linq;

$seq = Enumerable::range(0, 100);

// group in ten sections (0 to 10)
$groups = $seq->groupBy(function($item) {
                            return $item % 10;
                        });

// enumerate groups
foreach ($groups as $grp) {
    $key = $grp->key();

    // enumerate item of current group
    foreach ($grp as $grpItem) {
        //TODO
    }
}
```

### LINQ example

```php
use \System\Linq;

$seq = Enumerable::range(0, 10);

// group in 3 sections (0 to 2)
$groups = $seq->groupBy(function($item) {
                            return $item % 3;
                        });

// enumerate groups
foreach ($groups as $g) {
    // to use LINQ feature with the items
    // of the current group, the getIterator()
    // method has to be used, because
    // IGrouping itself is NO IEnumerable
    $seq = $g->getIterator();
}
```