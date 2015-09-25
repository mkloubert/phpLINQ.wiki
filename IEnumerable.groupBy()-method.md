# IEnumerable->groupBy($keySelector [, $keyComparer]) method

Groups the elements of the sequence (s. [GroupBy()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.groupby%28v=vs.100%29.aspx)).

## Syntax

```php
public function groupBy(callable $keySelector
                        [, callable $keyComparer = null ]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | [[callable|Callable]]  | The function that provides the key for an element.  |
| $keyEqualityComparer  | [[callable|Callable]]  | [OPTIONAL] The optional equality comparer for the keys. DEFAULT value is `NULL`.  |

### $keySelector

The selector that returns the key for an item.

```php
function (mixed $item, IIndexedItemContext $ctx) : mixed;
```

#### $item

The current item.

#### $ctx

The current [[item context|System.Collections.IIndexedItemContext interface]].

### $keyEqualityComparer

The comparer that checks if two keys are the same:

```php
function (mixed $itemKey1, mixed $itemKey2) : mixed;
```

#### $itemKey1

One key that should be compared with `$itemKey2`.

#### $itemKey2

Another key that should be compared with `$itemKey1`.

## Result

[[Sequence|System.Collections.IEnumerable interface]] of grouped elements as [[IGrouping|System.Linq.IGrouping interface]] objects.

## Examples

```php
use \System\Linq\Enumerable;
use \System\Linq\IGrouping;

$seq = Enumerable::fromValues(true,
                              5979,
                              '',
                              'TM',
                              false,
                              '23979',
                              'MK',
                              null);

// [other]
//   - (true)
// [number]
//   - 5979
//   - '23979'
// [empty]
//   - ''
//   - (false)
//   - (null)
// [string]
//   - 'TM'
//   - 'MK'
$grps = $seq->groupBy(function($item) {
                          if (is_numeric($item)) {
                              return 'number';
                          }

                          if (empty($item)) {
                              return 'empty';
                          }

                          if (is_string($item)) {
                              return 'string';
                          }

                          return 'other';
                      });

// enumerate groups
foreach ($grps as $g) {
    /* @var IGrouping $g */

    // [0] 'other'
    // [1] 'number'
    // [2] 'empty'
    // [3] 'string'
    $key = $g->key();

    // enumerate elements of current group
    foreach ($g as $item) {
        //TODO
    }
}
```