# IEnumerable->toLookup([$keySelector [, $keyComparer [, $elementSelector]]]) method

Converts that sequence to a lookup object (s. [ToLookup()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.tolookup%28v=vs.100%29.aspx)).

## Syntax

```php
public function toLookup([ callable $keySelector = null
                         [, equality_comparer $keyComparer = null
                         [, callable $elementSelector = null ]]]) : ILookup;
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | [[callable|Callable]]  | The function that provides the key for an element.  |
| $keyEqualityComparer  | [[equality_comparer|Equality comparer]]  | [OPTIONAL] The comparer for the keys.  |
| $elementSelector  | [[callable|Callable]]  | [OPTIONAL] Selects the final element.  |

### $keySelector

Provides the key for an element (s. [[groupBy()|IEnumerable.groupBy() method]]).

### $keyComparer

Checks if two keys are the same (s. [[groupBy()|IEnumerable.groupBy() method]]).

### $elementSelector

Selects the final element (s. [[select()|IEnumerable.select() method]]).

## Result

The new [[lookup|System.Linq.ILookup interface]] object.

## Examples

### Default (lambda expression)

```php
use \System\Linq\Enumerable;
use \System\Linq\IGrouping;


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
              new Pet("Sparky"   , $persons[0]),
              new Pet("Asta"     , $persons[1]));

$petSeq = Enumerable::create($pets);

$lu = $petSeq->toLookup('$x => $x->Owner->Name');

// 4: 'Marcel', 'Yvonne', 'Tanja', 'Josefine'
$cnt = count($lu);

// all are (true)
$e1 = isset($lu['Marcel']);
$e2 = $lu->offsetExists('Yvonne');
$e3 = $lu->containsKey('Tanja');
$e4 = isset($lu['Josefine']);

// (false)
$e5 = isset($lu['Julia']);

foreach ($lu as $grp) {
    /* @var IGrouping $grp */
    
    // enumerate items of current group
    foreach ($grp as $item) {
        /* @var Pet $item */
    }
}
```

### Default (closure)

```php
use \System\Linq\Enumerable;
use \System\Linq\IGrouping;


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
              new Pet("Sparky"   , $persons[0]),
              new Pet("Asta"     , $persons[1]));

$petSeq = Enumerable::create($pets);

$lu = $petSeq->toLookup(function(Pet $pet) {
                            return $pet->Owner->Name;
                        });

// 4: 'Marcel', 'Yvonne', 'Tanja', 'Josefine'
$cnt = count($lu);

// all are (true)
$e1 = isset($lu['Marcel']);
$e2 = $lu->offsetExists('Yvonne');
$e3 = $lu->containsKey('Tanja');
$e4 = isset($lu['Josefine']);

// (false)
$e5 = isset($lu['Julia']);

foreach ($lu as $grp) {
    /* @var IGrouping $grp */
    
    // enumerate items of current group
    foreach ($grp as $item) {
        /* @var Pet $item */
    }
}
```