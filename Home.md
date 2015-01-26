# phpLINQ Wiki

## Dictionary

### Methods

| Name  | Description  |
| ------------- | ------------- |
| fromValues  | Creates a new instance from a list of values.  |

## IDictionary

### Methods

| Name  | Description  |
| ------------- | ------------- |
| add  | Adds a new entry.  |
| clear  | Removes all entries.  |
| containsKey  | Checks if a key exists.  |
| isFixedSize  | Gets a value indicating whether the dictionary object has a fixed size.  |
| isReadOnly  | Gets a value indicating whether the dictionary object is read-only.  |
| isSynchronized  | Gets a value indicating whether the dictionary object is thread-safe.  |
| keys  | Returns all keys.  |
| remove  | Removes an entry by key.  |
| removeKey  | Same as remove().  |
| values  | Returns all values.  |

## IEnumerable

### Methods

| Name  | Description  |
| ------------- | ------------- |
| all  | Determines whether all elements of the sequence satisfy a condition.  |
| any  | Determines whether any element of the sequence exists or satisfies a condition.  |
| average  | Computes the average of that sequence.  |
| cast  | Casts all elements of the sequence to a new type.  |
| concat  | Concatenates that sequence with another.  |
| contains  | Determines whether the sequence contains a specified element.  |
| firstOrDefault  | Returns the first element of the sequence, or a default value if no element is found.  |
| lastOrDefault  | Returns the last element of the sequence, or a default value if no element is found.  |
| max  | Gets the maximum value of that sequence.  |
| min  | Gets the minimum value of that sequence.  |
| multiply  | Multiplies all values of that sequence.  |
| ofType  | Filters all elements of the sequence with a specific type.  |
| reset  | Same as [rewind()|http://php.net/manual/en/iterator.rewind.php].  |
| select  | Projects each element of that sequence to a new value.  |
| selectMany  | Projects each element (that have to be iterators or arrays) of that sequence to a new sequence and flattens the resulting sequences into one sequence.  |
| skip  | Skips a number of elements.  |
| skipWhile  | Bypasses elements in that sequence as long as a specified condition is true and then returns the remaining elements.  |
| sum  | Calculates the sum of all elements of that sequence.  |
| take  | Takes a number of elements.  |
| takeWhile  | Takes elements in that sequence as long as a specified condition is true.  |
| toArray  | Converts that sequence to a new PHP array.  |
| toDictionary  | Converts that sequence to a new PHP array that is similar to a hashtable / dictionary.  |
| where  | Filters the elements of that sequence.  |

## Enumerable

### Methods

| Name  | Description  |
| ------------- | ------------- |
| createEmpty  | Creates a new empty sequence.  |
| fromArray  | Creates a new sequence from a PHP array.  |
| fromValues  | Creates a new sequence from a list of values.  |
| range  | Generates a new sequence of numbers within a specified range.  |
| repeat  | Generates a new sequence that contains one repeated value or object.  |


