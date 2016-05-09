#### Example
```php
use pandaac\Exporter\Exporter;
use pandaac\Exporter\Parsers\Monsters;

$monsters = new Exporter(
  new Parsers\Monsters('./data/monsters/monsters.xml')
);

$monsters->getParser()->disableRecursion();

// do something with $monsters...
```

#### JSON
```php
$response = $monsters->exportJson();
```
```json
[
  {
    "name": "Amazon",
    "file": "~/OpenTibia/data/monsters/Amazons/amazon.xml"
  },
  {
    "name": "Valkyrie",
    "file": "~/OpenTibia/data/monsters/Amazons/valkyrie.xml"
  },
  {
    "name": "Carrion Worm",
    "file": "~/OpenTibia/data/monsters/Annelids/carrion worm.xml"
  },

  ...
]
```

#### PHP
```php
$response = $monsters->export();
```
```php
array(3) {
  [0]=>
  array(2) {
    ["name"]=>
    string(6) "Amazon"
    ["file"]=>
    string(85) "~/OpenTibia/data/monsters/Amazons/amazon.xml"
  }
  [1]=>
  array(2) {
    ["name"]=>
    string(8) "Valkyrie"
    ["file"]=>
    string(87) "~/OpenTibia/data/monsters/Amazons/valkyrie.xml"
  }
  [2]=>
  array(2) {
    ["name"]=>
    string(12) "Carrion Worm"
    ["file"]=>
    string(92) "~/OpenTibia/data/monsters/Annelids/carrion worm.xml"
  }

  ...
}
```