# IEnumerable->toLookup([$keySelector [, $keyComparer [, $elementSelector]]]) method

Converts that sequence to a lookup object (s. [ToLookup()](https://msdn.microsoft.com/en-us/library/vstudio/system.linq.enumerable.tolookup%28v=vs.100%29.aspx)).

## Syntax

```php
public ILookup toLookup([callable $keySelector = null [, callable $keyComparer = null [, callable $elementSelector = null]]]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| $keySelector  | callable  | [OPTIONAL] The function that provides the key for an element.  |
| $keyComparer  | callable  | [OPTIONAL] The comparer for the keys.  |
| $elementSelector  | callable  | [OPTIONAL] The custom element selector to use.  |

## Result

The lookup object.

## Examples

```php
use \System\Linq;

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

$personSeq = Enumerable::fromArray($persons);
$petSeq    = Enumerable::fromArray($pets);

$lu = $petSeq->toLookup(function($orgKey, $pet) {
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
    // $grp is an IGrouping object

    $key = $grp->key();
    foreach ($grp as $item) {
        // enumerate items of current group
    }
}
```