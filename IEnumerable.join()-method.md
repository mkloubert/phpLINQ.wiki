# IEnumerable->join($inner, $outerKeySelector, $innerKeySelector, $resultSelector [, $keyComparer]) method

Correlates the elements of that sequence and another based on matching keys (s. [Join()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.join%28v=vs.100%29.aspx)).

## Syntax

```php
public function join(sequence $inner,
                     callable $outerKeySelector,
                     callable $innerKeySelector,
                     callable $resultSelector
                     [, callable $keyComparer = null ]) : IEnumerable;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $inner  | [[sequence|Sequence]]  | The other sequence.  |
| $outerKeySelector  | [[callable|Callable]]  | The key selector for the items of that sequence.  |
| $innerKeySelector  | [[callable|Callable]]  | The key selector for the items of the other sequence.  |
| $resultSelector  | [[callable|Callable]]  | The function that provides the result value for two matching elements.  |
| $keyComparer  | [[callable|Callable]]  | [OPTIONAL] The custom key comparer.  |

### $inner

The other sequence.

### $outerKeySelector

The key selector for an item of that sequence that should be compared with the key of an item from the other sequence:

```php
function (mixed $item, IIndexedItemContext $ctx) : mixed;
```

#### $item

The current outer item.

#### $ctx

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item`.

### $innerKeySelector

The key selector for an item of the other that should be compared with the key of an item from that sequence:

```php
function (mixed $item, IIndexedItemContext $ctx) : mixed;
```

#### $item

The current inner item.

#### $ctx

The [[item context|System.Collections.IIndexedItemContext interface]] for `$item`.

### $resultSelector

The selector that returns the result of two corresponing items from the sequences.

```php
function (mixed $outerItem, mixed $innerItem) : mixed;
```

#### $outerItem

An item from that sequence.

#### $innerItem

An corresponding item of `$outerItem` from the other sequence.

### $keyComparer

The equality comparer that checks if two item keys are equal or not.

```php
function (mixed $outerKey, mixed $innerKey) : bool;
```

#### $outerKey

The key of an item from that sequence.

#### $innerKey

The key of an item from the other sequence.

## Result

The new [[sequence|System.Collections.IEnumerable interface]].

## Examples

### Lambda expressions

```php
use \System\Linq\Enumerable;

class Person {
    public function __construct($name) {
        $this->Name = $name;
    }
	
    public $Name;
}

class Pet {
    public function __construct($name, Person $owner) {
        $this->Name = $name;
        $this->Owner = $owner;
    }
	
    public $Name;
    public $Owner;
}

$persons = array(new Person("Tanja"),
                 new Person("Marcel"),
                 new Person("Yvonne"),
                 new Person("Josefine"));

$pets = array(new Pet("Gina"     , $persons[1]),
              new Pet("Schnuffi" , $persons[1]),
              new Pet("Schnuffel", $persons[2]),
              new Pet("WauWau"   , $persons[0]),
              new Pet("Lulu"     , $persons[3]),
              new Pet("Asta"     , $persons[1]));

$personSeq = Enumerable::create($persons);
$petSeq    = Enumerable::create($pets);

$joined = $personSeq->join($petSeq,
                           '$person => $person->Name',
                           '$pet => $pet->Owner->Name',
                           '($person, $pet) => sprintf("Owner: %s; Pet: %s", $person->Name, $pet->Name)');

foreach ($joined as $item) {
    // [0] 'Owner: Tanja; Pet: WauWau'
    // [1] 'Owner: Marcel; Pet: Gina'
    // [2] 'Owner: Marcel; Pet: Schnuffi'
    // [3] 'Owner: Marcel; Pet: Asta'
    // [4] 'Owner: Yvonne; Pet: Schnuffel'
    // [5] 'Owner: Josefine; Pet: Lulu'
}
```

### Closures

```php
use \System\Linq\Enumerable;

class Person {
    public function __construct($name) {
        $this->Name = $name;
    }
	
    public $Name;
}

class Pet {
    public function __construct($name, Person $owner) {
        $this->Name = $name;
        $this->Owner = $owner;
    }
	
    public $Name;
    public $Owner;
}

$persons = array(new Person("Tanja"),
                 new Person("Marcel"),
                 new Person("Yvonne"),
                 new Person("Josefine"));

$pets = array(new Pet("Gina"     , $persons[1]),
              new Pet("Schnuffi" , $persons[1]),
              new Pet("Schnuffel", $persons[2]),
              new Pet("WauWau"   , $persons[0]),
              new Pet("Lulu"     , $persons[3]),
              new Pet("Asta"     , $persons[1]));

$personSeq = Enumerable::create($persons);
$petSeq    = Enumerable::create($pets);

$joined = $personSeq->join($petSeq,
                           function (Person $person) {
                               return $person->Name;
                           },
                           function (Pet $pet) {
                               return $pet->Owner->Name;
                           },
                           function (Person $person, Pet $pet) {
                               return sprintf("Owner: %s; Pet: %s",
                                              $person->Name,
                                              $pet->Name);
                           });

foreach ($joined as $item) {
    // [0] 'Owner: Tanja; Pet: WauWau'
    // [1] 'Owner: Marcel; Pet: Gina'
    // [2] 'Owner: Marcel; Pet: Schnuffi'
    // [3] 'Owner: Marcel; Pet: Asta'
    // [4] 'Owner: Yvonne; Pet: Schnuffel'
    // [5] 'Owner: Josefine; Pet: Lulu'
}
```