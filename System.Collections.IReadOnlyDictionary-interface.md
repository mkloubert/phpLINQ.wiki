# System.Collections.IReadOnlyDictionary interface

Describes a dictionary that provides methods for read operations.

## Syntax

```php
interface IReadOnlyDictionary extends \ArrayAccess
                                      \System\Collections\IEnumerable;
```

## Inherited from

* [ArrayAccess](http://php.net/manual/en/class.arrayaccess.php)
* [[IEnumerable|System.Collections.IEnumerable interface]]

## Methods

| Name  | Description  |
| ------------- | ------------- |
| [[asReadOnly()|IReadOnlyDictionary.asReadOnly() method]]  | Returns that dictionary as read-only version.  |
| [[containsKey()|IReadOnlyDictionary.containsKey() method]]  | Checks if a key exists or not.  |
| [[keys()|IReadOnlyDictionary.keys() method]]  | Returns all keys of that dictionary.  |
| [[values()|IReadOnlyDictionary.values() method]]  | Returns all values of that dictionary.  |
