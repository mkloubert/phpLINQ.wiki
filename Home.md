# phpLINQ Wiki

## Getting started

Include class files manually or via [autoloader](http://php.net/manual/en/language.oop5.autoload.php):

```php
require_once './System/Collections/Generic/IEnumerable.php';
require_once './System/Collections/Generic/EnumerableException.php';
require_once './System/Collections/Generic/ISet.php';
require_once './System/Linq/IGrouping.php';
require_once './System/Linq/ILookup.php';
require_once './System/Collections/IList.php';
require_once './System/Collections/IDictionary.php';
require_once './System/Collections/Generic/EnumerableBase.php';
require_once './System/Collections/Generic/Set.php';
require_once './System/Collections/Collection.php';
require_once './System/Collections/DictionaryEntry.php';
require_once './System/Collections/Dictionary.php';
require_once './System/Linq/Enumerable.php';
require_once './System/Linq/Grouping.php';
require_once './System/Linq/Lookup.php';
```

Create a sequence with methods that are similar to [LINQ extension methods](https://msdn.microsoft.com/en-us/library/system.linq.enumerable%28v=vs.100%29.aspx):

```php
use \System\Linq;

$seq = Enumerable::fromValues(5979, 'TM', null, "MK", 23979);
foreach ($seq as $item) {
    //TODO
}
```

## Classes and interfaces

### Collection

Common implementation of _IList_ interface.

#### Syntax

```php
namespace System\Collections;

class Collection implements IList;
```

### Dictionary

Common implementation of _IDictionary_ interface.

#### Syntax

```php
namespace System\Collections;

class Dictionary implements IDictionary;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[fromValues()\|Dictionary.fromValues()-method]]  | Creates a new instance from a list of values.  |

### Enumerable

Common implementation of _IEnumerable_ interface.

#### Syntax

```php
namespace System\Linq;

use \System\Collections\Generic\IEnumerable;

class Enumerable implements IEnumerable;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[createEmpty()\|Enumerable.createEmpty()-method]]  | Creates a new empty sequence.  |
| [[fromArray()\|Enumerable.fromArray()-method]]  | Creates a new sequence from a PHP array.  |
| [[fromValues()\|Enumerable.fromValues()-method]]  | Creates a new sequence from a list of values.  |
| [[range()\|Enumerable.range()-method]]  | Generates a new sequence of numbers within a specified range.  |
| [[repeat()\|Enumerable.repeat()-method]]  | Generates a new sequence that contains one repeated value or object.  |

### Grouping

Group of elements.

#### Syntax

```php
namespace System\Linq;

class Grouping extends IGrouping;
```

### IDictionary

Implementation of [.NET IDictionary](https://msdn.microsoft.com/en-us/library/system.collections.idictionary%28v=vs.110%29.aspx) interface.

#### Syntax

```php
namespace System\Collections;

use \System\Collections\Generic\IEnumerable;

interface IDictionary extends \ArrayAccess, IEnumerable;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[add()\|IDictionary.add()-method]]  | Adds a new entry.  |
| [[clear()\|IDictionary.clear()-method]]  | Removes all entries.  |
| [[containsKey()\|IDictionary.containsKey()-method]]  | Checks if a key exists.  |
| [[isFixedSize()\|IDictionary.isFixedSize()-method]]  | Gets a value indicating whether the dictionary object has a fixed size.  |
| [[isReadOnly()\|IDictionary.isReadOnly()-method]]  | Gets a value indicating whether the dictionary object is read-only.  |
| [[isSynchronized()\|IDictionary.isSynchronized()-method]]  | Gets a value indicating whether the dictionary object is thread-safe.  |
| [[keys()\|IDictionary.keys()-method]]  | Returns all keys.  |
| [[remove()\|IDictionary.remove()-method]]  | Removes an entry by key.  |
| [[removeKey()\|IDictionary.remove()-method]]  | Same as [[remove()|IDictionary.remove()-method]].  |
| [[values()\|IDictionary.values()-method]]  | Returns all values.  |

### IEnumerable

Implementation of [.NET IEnumerable](https://msdn.microsoft.com/en-us/library/system.collections.ienumerable%28v=vs.110%29.aspx) interface with [LINQ](https://msdn.microsoft.com/en-us/library/system.linq.enumerable%28v=vs.100%29.aspx) support.

#### Syntax

```php
namespace System\Collections\Generic;

interface IEnumerable extends \Countable, \Iterator;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[all()\|IEnumerable.all()-method]]  | Determines whether all elements of the sequence satisfy a condition.  |
| [[any()\|IEnumerable.any()-method]]  | Determines whether any element of the sequence exists or satisfies a condition.  |
| [[average()\|IEnumerable.average()-method]]  | Computes the average of that sequence.  |
| [[cast()\|IEnumerable.cast()-method]]  | Casts all elements of the sequence to a new type.  |
| [[concat()\|IEnumerable.concat()-method]]  | Concatenates that sequence with another.  |
| [[contains()\|IEnumerable.contains()-method]]  | Determines whether the sequence contains a specified element.  |
| [[count()\|IEnumerable.count()-method]]  | Gets the number of elements of that sequence.  |
| [[defaultIfEmpty()\|IEnumerable.defaultIfEmpty()-method]]  | Returns the elements of the sequence or a sequence with default values if the current sequence is empty.  |
| [[distinct()\|IEnumerable.distinct()-method]]  | Returns a distinct sequence.  |
| [[elementAtOrDefault()\|IEnumerable.elementAtOrDefault()-method]]  | Returns a value at a specific position or a default value if not found.  |
| [[except()\|IEnumerable.except()-method]]  | Produces the difference between that sequence and another.  |
| [[firstOrDefault()\|IEnumerable.firstOrDefault()-method]]  | Returns the first element of the sequence, or a default value if no element is found.  |
| [[groupBy()\|IEnumerable.groupBy()-method]]  | Groups the elements of the current sequence.  |
| [[groupJoin()\|IEnumerable.groupJoin()-method]]  | Correlates the elements of that sequence and another based on matching keys and groups them.  |
| [[intersect()\|IEnumerable.intersect()-method]]  | Produces the set intersection of that sequence and another.  |
| [[join()\|IEnumerable.join()-method]]  | Correlates the elements of that sequence and another based on matching keys.  |
| [[lastOrDefault()\|IEnumerable.lastOrDefault()-method]]  | Returns the last element of the sequence, or a default value if no element is found.  |
| [[max()\|IEnumerable.max()-method]]  | Gets the maximum value of that sequence.  |
| [[min()\|IEnumerable.min()-method]]  | Gets the minimum value of that sequence.  |
| [[multiply()\|IEnumerable.multiply()-method]]  | Multiplies all values of that sequence.  |
| [[ofType()\|IEnumerable.ofType()-method]]  | Filters all elements of the sequence with a specific type.  |
| [[order()\|IEnumerable.order()-method]]  | Sorts the sequence in ascending order by using the elements as sort values.  |
| [[orderBy()\|IEnumerable.orderBy()-method]]  | Sorts the sequence in ascending order.  |
| [[orderByDescending()\|IEnumerable.orderByDescending()-method]]  | Sorts the sequence in descending order.  |
| [[orderDescending()\|IEnumerable.orderDescending()-method]]  | Sorts the sequence in decending order by using the elements as sort values.  |
| [[product()\|IEnumerable.multiply()-method]]  | Multiplies all values of that sequence.  |
| [[reset()\|IEnumerable.reset()-method]]  | Same as [rewind()](http://php.net/manual/en/iterator.rewind.php).  |
| [[reverse()\|IEnumerable.reverse()-method]]  | Reverses the order of the sequence.  |
| [[select()\|IEnumerable.select()-method]]  | Projects each element of that sequence to a new value.  |
| [[selectMany()\|IEnumerable.selectMany()-method]]  | Projects each element (that have to be iterators or arrays) of that sequence to a new sequence and flattens the resulting sequences into one sequence.  |
| [[sequenceEqual()\|IEnumerable.sequenceEqual()-method]]  | Checks if the items of that sequence are all equal with the items of another one.  |
| [[singleOrDefault()\|IEnumerable.singleOrDefault()-method]]  | Returns the one and only element of the sequence, or a default value if no element is found. If more than one element is found, an exception is thrown.  |
| [[skip()\|IEnumerable.skip()-method]]  | Skips a number of elements.  |
| [[skipWhile()\|IEnumerable.skipWhile()-method]]  | Bypasses elements in that sequence as long as a specified condition is true and then returns the remaining elements.  |
| [[stringConcat()\|IEnumerable.stringConcat()-method]]  | Concats the elements of that sequence to one string.  |
| [[stringJoin()\|IEnumerable.stringJoin()-method]]  | Joins the elements of that sequence to one string.  |
| [[sum()\|IEnumerable.sum()-method]]  | Calculates the sum of all elements of that sequence.  |
| [[take()\|IEnumerable.take()-method]]  | Takes a number of elements.  |
| [[takeWhile()\|IEnumerable.takeWhile()-method]]  | Takes elements in that sequence as long as a specified condition is true.  |
| [[toArray()\|IEnumerable.toArray()-method]]  | Converts that sequence to a new PHP array.  |
| [[toDictionary()\|IEnumerable.toDictionary()-method]]  | Converts that sequence to a hashtable / dictionary.  |
| [[toLookup()\|IEnumerable.toLookup()-method]]  | Converts that sequence to a lookup object.  |
| [[toSet()\|IEnumerable.toSet()-method]]  | Returns a new set of that sequence.  |
| [[union()\|IEnumerable.union()-method]]  | Produces the set union of that sequence and another.  |
| [[where()\|IEnumerable.where()-method]]  | Filters the elements of that sequence.  |
| [[zip()\|IEnumerable.zip()-method]]  | Applies a specified function to the corresponding elements of that sequence and another, producing a sequence of the results.  |

### IGrouping

Implementation of [.NET IGrouping](https://msdn.microsoft.com/en-us/library/vstudio/bb344977%28v=vs.100%29.aspx) interface.

#### Syntax

```php
namespace System\Linq;

interface IGrouping extends \Countable, \IteratorAggregate;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[count()\|IGrouping.count()-method]]  | Gets the number of elements of that group.  |
| [[getIterator()\|IGrouping.getIterator()-method]]  | Gets the sequence with the elements of that group. This is useful to use LINQ with the elements of that group (s. _IEnumerable_).  |
| [[key()\|IGrouping.key()-method]]  | Gets the key value of that group.  |

### IList

Implementation of [.NET IList](https://msdn.microsoft.com/en-us/library/system.collections.ilist%28v=vs.110%29.aspx) interface.

#### Syntax

```php
namespace System\Collections;

use \System\Collections\Generic\IEnumerable;

interface IList extends \ArrayAccess, IEnumerable;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[add()\|IList.add()-method]]  | Adds a new item.  |
| [[addItems()\|IList.addItems()-method]]  | Adds a list of items.  |
| [[addRange()\|IList.addRange()-method]]  | Adds a range of items.  |
| [[clear()\|IList.clear()-method]]  | Removes all items.  |
| [[containsItem()\|IList.containsItem()-method]]  | Checks if the list contains an item.  |
| [[indexOf()\|IList.indexOf()-method]]  | Returns the index of the first occurence of a value / item.  |
| [[insert()\|IList.insert()-method]]  | Inserts an item into that list.  |
| [[isFixedSize()\|IList.isFixedSize()-method]]  | Gets a value indicating whether the list object has a fixed size.  |
| [[isReadOnly()\|IList.isReadOnly()-method]]  | Gets a value indicating whether the list object is read-only.  |
| [[isSynchronized()\|IList.isSynchronized()-method]]  | Gets a value indicating whether the list object is thread-safe.  |
| [[remove()\|IList.remove()-method]]  | Removes an item.  |
| [[removeAt()\|IList.removeAt()-method]]  |Removes an item at a specific position.  |


### ILookup

Implementation of [.NET ILookup](https://msdn.microsoft.com/en-us/library/bb534291%28v=vs.110%29.aspx) interface.

#### Syntax

```php
namespace System\Linq;

use \System\Collections\Generic\IEnumerable;

interface ILookup extends \Countable, \ArrayAccess, IEnumerable;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[count()\|ILookup.count()-method]]  | Gets the number of groups the lookup contains.  |
| [[containsKey()\|ILookup.containsKey()-method]]  | Checks if a key exists.  |

### ISet

Describes a set collection.

#### Syntax

```php
namespace System\Collections\Generic;

interface ISet extends IEnumerable;
```

#### Methods

| Name  | Description  |
| ------------- | ------------- |
| [[add()\|ISet.add()-method]]  | Adds an item.  |
| [[clear()\|ISet.clear()-method]]  | Removes all items.  |
| [[containsItem()\|ISet.containsItem()-method]]  | Checks if the set contains an item.  |
| [[isReadOnly()\|ISet.isReadOnly()-method]]  | Gets a value indicating whether the set object is read-only.  |
| [[remove()\|ISet.remove()-method]]  | Removes an item.  |

### Lookup

Common implementation of _ILookup_ interface.

#### Syntax

```php
namespace System\Linq;

class Lookup implements ILookup;
```

### Set

Common implementation of _ISet_ interface.

#### Syntax

```php
namespace System\Collections\Generic;

class Set implements ISet;
```
