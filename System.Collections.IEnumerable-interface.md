# System.Collections.IEnumerable interface

Describes a sequence.

## Syntax

```php
interface IEnumerable extends \Countable,
                              \Iterator,
                              \Serializable
                              \System\IObject;
```

## Methods

| Name  | Description  |
| ------------- | ------------- |
| [[aggregate()|IEnumerable.aggregate() method]]  | Applies an accumulator function over the sequence.  |
| [[all()|IEnumerable.all() method]]  | Checks if all items match a condition. An empty sequence will return (true).  |
| [[any()|IEnumerable.any() method]]  | Checks if there is at least one element that matches a condition.  |
| [[appendToArray()|IEnumerable.appendToArray() method]]  | Appends the items of that sequence to an array.  |
| [[asEnumerable()|IEnumerable.asEnumerable() method]]  | Returns that instance as sequence.  |
| [[asResettable()|IEnumerable.asResettable() method]]  | Returns a version of that sequence that can be resetted.  |
| [[average()|IEnumerable.average() method]]  | Calculates the average value of all values of that sequence.  |
| [[cast()|IEnumerable.cast() method]]  | Casts all items of that class to a specific type.  |
| [[concat()|IEnumerable.concat() method]]  | Concats the items of that sequence with one or more others.  |
| [[concatToString()|IEnumerable.concatToString() method]]  | Concats all items of that sequence to one string.  |
| [[concatValues()|IEnumerable.concatValues() method]]  | Concats the items of that sequence with a list of values.  |
| [[contains()|IEnumerable.contains() method]]  | Checks if that sequence contains an item.  |
| [[defaultArrayIfEmpty()|IEnumerable.defaultArrayIfEmpty() method]]  | Returns a default sequence if that sequence is empty.  |
| [[defaultIfEmpty()|IEnumerable.defaultIfEmpty() method]]  | Returns a default sequence if that sequence is empty.  |
| [[distinct()|IEnumerable.distinct() method]]  | Removes duplicates.  |
| [[each()|IEnumerable.each() method]]  | Iterates over that sequence by using a callable.  |
| [[elementAt()|IEnumerable.elementAt() method]]  | Returns an element at a specific position.  |
| [[elementAtOrDefault()|IEnumerable.elementAtOrDefault() method]]  | Returns an element at a specific position.  |
| [[except()|IEnumerable.except() method]]  | Returns the items of that sequence except the items of other one.  |
| [[first()|IEnumerable.first() method]]  | Returns the first matching value of that sequence.  |
| [[firstOrDefault()|IEnumerable.firstOrDefault() method]]  | Returns the first matching value of that sequence or a default value if not found.  |
| [[groupBy()|IEnumerable.groupBy() method]]  | Groups the items of that sequence.  |
| [[groupJoin()|IEnumerable.groupJoin() method]]  | Correlates the elements of that sequence and another based on matching keys and groups items.  |
| [[intersect()|IEnumerable.intersect() method]]  | Returns the intersection of this sequence and another.  |
| [[isEmpty()|IEnumerable.isEmpty() method]]  | Gets if that sequence does not contain items anymore.  |
| [[isNotEmpty()|IEnumerable.isNotEmpty() method]]  | Gets if that sequence still contains items or not.  |
| [[join()|IEnumerable.join() method]]  | Correlates the elements of that sequence and another based on matching keys.  |
| [[joinToString()|IEnumerable.joinToString() method]]  | Joins all items of that sequence to one string by using a separator.  |
| [[joinToStringCallback()|IEnumerable.joinToStringCallback() method]]  | Joins all items of that sequence to one string by using a separator.  |
| [[last()|IEnumerable.last() method]]  | Returns the last matching value of that sequence.  |
| [[lastOrDefault()|IEnumerable.lastOrDefault() method]]  | Returns the last matching value of that sequence or a default value if not found.  |
| [[max()|IEnumerable.max() method]]  | Gets the maximum value of that sequence.  |
| [[min()|IEnumerable.min() method]]  | Gets the minimum value of that sequence.  |
| [[ofType()|IEnumerable.ofType() method]]  | Returns the items of a specific type.  |
| [[order()|IEnumerable.order() method]]  | Orders the items of that sequence ascending by using the items as sort value.  |
| [[orderBy()|IEnumerable.orderBy() method]]  | Orders the items of that sequence ascending by using a specific sort value.  |
| [[orderByDescending()|IEnumerable.orderByDescending() method]]  | Orders the items of that sequence descending by using a specific sort value.  |
| [[orderDescending()|IEnumerable.orderDescending() method]]  | Orders the items of that sequence descending by using the items as sort value.  |
| [[product()|IEnumerable.product() method]]  | Calculates the product of the items.  |
| [[randomize()|IEnumerable.randomize() method]]  | Randomizes the order of that sequence.  |
| [[reset()|IEnumerable.reset() method]]  | Resets the sequence and returns it.  |
| [[reverse()|IEnumerable.reverse() method]]  | Returns the items of that sequence in reverse order.  |
| [[select()|IEnumerable.select() method]]  | Projects each element of that sequence to a new sequence.  |
| [[selectMany()|IEnumerable.selectMany() method]]  | Projects each element of that sequence to an IEnumerable and flattens the resulting sequences into one sequence.  |
| [[sequenceEqual()|IEnumerable.sequenceEqual() method]]  | Checks if another sequence has the same elements as that sequence.  |
| [[single()|IEnumerable.single() method]]  | Returns the one and only matching element in that sequence.  |
| [[singleOrDefault()|IEnumerable.singleOrDefault() method]]  | Returns the one and only matching element in that sequence or a default value if not found.  |
| [[skip()|IEnumerable.skip() method]]  | Skips a number of items.  |
| [[skipWhile()|IEnumerable.skipWhile() method]]  | Skips items while a condition matches.  |
| [[sum()|IEnumerable.sum() method]]  | Calculates the sum of the items.  |
| [[take()|IEnumerable.take() method]]  | Takes a number of items.  |
| [[takeWhile()|IEnumerable.takeWhile() method]]  | Takes items while a condition matches.  |
| [[toArray()|IEnumerable.toArray() method]]  | Returns the items of that sequence as array.  |
| [[toDictionary()|IEnumerable.toDictionary() method]]  | Creates a new dictionary from that sequence.  |
| [[toJson()|IEnumerable.toJson() method]]  | Converts that sequence to a JSON string.  |
| [[toList()|IEnumerable.toList() method]]  | Converts that sequence to a new list.  |
| [[toLookup()|IEnumerable.toLookup() method]]  | Converts that sequence to a new lookup object.  |
| [[toSet()|IEnumerable.toSet() method]]  | Converts that sequence to a new set.  |
| [[union()|IEnumerable.union() method]]  | Produces the set union of that sequence and another.  |
| [[where()|IEnumerable.where() method]]  | Filters the items of that sequence.  |
| [[withNewKeys()|IEnumerable.withNewKeys() method]]  | Returns a new sequence with the same items BUT new keys.  |
| [[withNewKeysAndValues()|IEnumerable.withNewKeysAndValues() method]]  | Returns a new sequence with new keys AND items.  |
| [[zip()|IEnumerable.zip() method]]  | Applies a specified function to the corresponding elements of that sequence and another, producing a sequence of the results.  |

