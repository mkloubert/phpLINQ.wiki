# IDictionary.add() method

Adds a new entry (s. [Add()](https://msdn.microsoft.com/en-us/library/system.collections.idictionary.add%28v=vs.110%29.aspx)).

```php
use \System\Collections;

$dict = new Dictionary();

$dict->add('TM', 5979);
$dict->add('MK', 23979);

$a1 = $dict['TM'];    // 5979
$a2 = $dict['MK'];    // 23979
```