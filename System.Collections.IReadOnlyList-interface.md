# System.Collections.IReadOnlyList interface

Describes a list that provides methods for read operations.

## Syntax

```php
interface IReadOnlyList extends \ArrayAccess,
                                \System\Collections\IReadOnlyCollection;
```

## Inherited from

* [ArrayAccess](http://php.net/manual/en/class.arrayaccess.php)
* [[IReadOnlyCollection|System.Collections.IReadOnlyCollection interface]]

## Methods

| Name  | Description  |
| ------------- | ------------- |
| [[asReadOnly()|IReadOnlyList.asReadOnly() method]] | Returns that list as read-only version. |
| [[containsItem()|IReadOnlyList.containsItem() method]] | Checks if the list contains an item. |
| [[indexOf()|IReadOnlyList.indexOf() method]] | Returns the index of the first occurence of a value item. |
