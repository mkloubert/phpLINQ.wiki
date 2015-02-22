# IList->removeAt($index) method

Removes an item at a specific index (s. [RemoveAt()](https://msdn.microsoft.com/en-us/library/system.collections.ilist.removeat%28v=vs.110%29.aspx)).

## Syntax

```php
public void removeAt(int $index);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $index  | int  | The zero based index.  |

## Exceptions

| Type  | Description  |
| ------------- | ------------- |
| EnumerableException  | Index is out of range.  |

## Examples

```php
use \System\Collections;

$list = new Collection();

$list->add('TM');
$list->add('MK');

$list->removeAt(1);

foreach ($list as $item) {
    // [0] 'TM'
}
```