# ILookup->count() method

Gets the number of groups the lookup contains.

## Syntax

```php
public int count();
```

## Result

The number of groups.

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

// 4
$cnt = count($lu);
```