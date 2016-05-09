#### Example
```php
use pandaac\Exporter\Exporter;
use pandaac\Exporter\Parsers\Monsters;

$monsters = new Exporter(
  new Parsers\Monsters('./monsters/monsters.xml')
);

$options = [
  'health'        => false,
  'look'          => false,
  'targetchange'  => false,
  'flags'         => false,
  'attacks'       => false,
  'defenses'      => false,
  'elements'      => false,
  'voices'        => false,
  'summons'       => false,
  'loot'          => false,
];

// do something with $monsters...
```

#### JSON
```php
$response = $monsters->exportJson($options);
```
```json
[
  {
    "name": "Amazon",
    "nameDescription": "a amazon",
    "race": "blood",
    "experience": 60,
    "speed": 180,
    "manacost": 390
  },
  {
    "name": "Valkyrie",
    "nameDescription": "a valkyrie",
    "race": "blood",
    "experience": 85,
    "speed": 190,
    "manacost": 450
  },
  {
    "name": "Carrion Worm",
    "nameDescription": "a carrion worm",
    "race": "blood",
    "experience": 70,
    "speed": 160,
    "manacost": 380,
  },

  ...
]
```

#### PHP
```php
$response = $monsters->export($options);
```
```php
array(3) {
  [0]=>
  array(6) {
    ["name"]=>
    string(6) "Amazon"
    ["nameDescription"]=>
    string(8) "a amazon"
    ["race"]=>
    string(5) "blood"
    ["experience"]=>
    int(60)
    ["speed"]=>
    int(180)
    ["manacost"]=>
    int(390)
  }
  [1]=>
  array(6) {
    ["name"]=>
    string(8) "Valkyrie"
    ["nameDescription"]=>
    string(10) "a valkyrie"
    ["race"]=>
    string(5) "blood"
    ["experience"]=>
    int(85)
    ["speed"]=>
    int(190)
    ["manacost"]=>
    int(450)
  }
  [2]=>
  array(6) {
    ["name"]=>
    string(12) "Carrion Worm"
    ["nameDescription"]=>
    string(14) "a carrion worm"
    ["race"]=>
    string(5) "blood"
    ["experience"]=>
    int(70)
    ["speed"]=>
    int(160)
    ["manacost"]=>
    int(380)
  }

  ...
}
```