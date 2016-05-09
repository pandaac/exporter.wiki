#### Example
```php
use pandaac\Exporter\Exporter;
use pandaac\Exporter\Parsers\Monster;

$amazon = new Exporter(
  new Parsers\Monster('./data/monsters/Amazons/amazon.xml')
);

$options = [
  'health'        => true,
  'look'          => true,
  'targetchange'  => true,
  'flags'         => true,
  'attacks'       => true,
  'defenses'      => true,
  'elements'      => true,
  'voices'        => true,
  'summons'       => true,
  'loot'          => true,
];

// do something with $amazon...
```

#### JSON
```php
$amazon->exportJson($options);
```
```json
{
  "name": "Amazon",
  "nameDescription": "a amazon",
  "race": "blood",
  "experience": 60,
  "speed": 180,
  "manacost": 390,
  "health": {
    "now": 110,
    "max": 110
  },
  "look": {
    "type": 137,
    "head": 113,
    "body": 120,
    "legs": 114,
    "feet": 132,
    "corpse": 20323
  },
  "targetchange": {
    "interval": 4000,
    "chance": 10
  },
  "flags": {
    "summonable": 1,
    "attackable": 0,
    "hostile": 1,
    "illusionable": 1,
    "convinceable": 1,
    "pushable": 0,
    "canpushitems": 1,
    "canpushcreatures": 0,
    "targetdistance": 4,
    "staticattack": 90,
    "runonhealth": 10
  },
  "attacks": [
    {
      "name": "melee",
      "interval": 2000,
      "min": 0,
      "max": -45
    },
    {
      "name": "physical",
      "interval": 2000,
      "min": 0,
      "max": -40,
      "chance": 15,
      "range": 7,
      "attributes": {
        "shootEffect": "throwingknife"
      }
    }
  ],
  "defenses": {
    "armor": 10,
    "defense": 10
  },
  "elements": {
    "physicalPercent": -5,
    "deathPercent": -5
  },
  "voices": {
    "interval": 5000,
    "chance": 10,
    "sentences": [
      "Yeeee ha!",
      "Your head shall be mine!",
      "Your head will be mine!"
    ]
  },
  "loot": [
    {
      "id": 2148,
      "countmax": 20,
      "chance": 40000,
      "comment": "gold coin"
    },
    {
      "id": 2229,
      "countmax": 2,
      "chance": 80000,
      "comment": "skull"
    },
    {
      "id": 2379,
      "chance": 80000,
      "comment": "dagger"
    },
    {
      "id": 12400,
      "chance": 5000,
      "comment": "Protective Charm"
    },
    {
      "id": 2691,
      "chance": 30333,
      "comment": "brown bread"
    },
    {
      "id": 2385,
      "chance": 23000,
      "comment": "sabre"
    },
    {
      "id": 12399,
      "chance": 10000,
      "comment": "Girlish Hair Decoration"
    },
    {
      "id": 2050,
      "chance": 1005,
      "comment": "torch"
    },
    {
      "id": 2125,
      "chance": 287,
      "comment": "crystal necklace"
    },
    {
      "id": 2147,
      "chance": 161,
      "comment": "small ruby"
    }
  ]
}
```

#### PHP
```php
$amazon->export($options);
```
```php
array(15) {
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
  ["health"]=>
  array(2) {
    ["now"]=>
    int(110)
    ["max"]=>
    int(110)
  }
  ["look"]=>
  array(6) {
    ["type"]=>
    int(137)
    ["head"]=>
    int(113)
    ["body"]=>
    int(120)
    ["legs"]=>
    int(114)
    ["feet"]=>
    int(132)
    ["corpse"]=>
    int(20323)
  }
  ["targetchange"]=>
  array(2) {
    ["interval"]=>
    int(4000)
    ["chance"]=>
    int(10)
  }
  ["flags"]=>
  array(11) {
    ["summonable"]=>
    int(1)
    ["attackable"]=>
    int(0)
    ["hostile"]=>
    int(1)
    ["illusionable"]=>
    int(1)
    ["convinceable"]=>
    int(1)
    ["pushable"]=>
    int(0)
    ["canpushitems"]=>
    int(1)
    ["canpushcreatures"]=>
    int(0)
    ["targetdistance"]=>
    int(4)
    ["staticattack"]=>
    int(90)
    ["runonhealth"]=>
    int(10)
  }
  ["attacks"]=>
  array(2) {
    [0]=>
    array(4) {
      ["name"]=>
      string(5) "melee"
      ["interval"]=>
      int(2000)
      ["min"]=>
      int(0)
      ["max"]=>
      int(-45)
    }
    [1]=>
    array(7) {
      ["name"]=>
      string(8) "physical"
      ["interval"]=>
      int(2000)
      ["min"]=>
      int(0)
      ["max"]=>
      int(-40)
      ["chance"]=>
      int(15)
      ["range"]=>
      int(7)
      ["attributes"]=>
      array(1) {
        ["shootEffect"]=>
        string(13) "throwingknife"
      }
    }
  }
  ["defenses"]=>
  array(2) {
    ["armor"]=>
    int(10)
    ["defense"]=>
    int(10)
  }
  ["elements"]=>
  array(2) {
    ["physicalPercent"]=>
    int(-5)
    ["deathPercent"]=>
    int(-5)
  }
  ["voices"]=>
  array(3) {
    ["interval"]=>
    int(5000)
    ["chance"]=>
    int(10)
    ["sentences"]=>
    array(3) {
      [0]=>
      string(9) "Yeeee ha!"
      [1]=>
      string(24) "Your head shall be mine!"
      [2]=>
      string(23) "Your head will be mine!"
    }
  }
  ["loot"]=>
  array(10) {
    [0]=>
    array(4) {
      ["id"]=>
      int(2148)
      ["countmax"]=>
      int(20)
      ["chance"]=>
      int(40000)
      ["comment"]=>
      string(9) "gold coin"
    }
    [1]=>
    array(4) {
      ["id"]=>
      int(2229)
      ["countmax"]=>
      int(2)
      ["chance"]=>
      int(80000)
      ["comment"]=>
      string(5) "skull"
    }
    [2]=>
    array(3) {
      ["id"]=>
      int(2379)
      ["chance"]=>
      int(80000)
      ["comment"]=>
      string(6) "dagger"
    }
    [3]=>
    array(3) {
      ["id"]=>
      int(12400)
      ["chance"]=>
      int(5000)
      ["comment"]=>
      string(16) "Protective Charm"
    }
    [4]=>
    array(3) {
      ["id"]=>
      int(2691)
      ["chance"]=>
      int(30333)
      ["comment"]=>
      string(11) "brown bread"
    }
    [5]=>
    array(3) {
      ["id"]=>
      int(2385)
      ["chance"]=>
      int(23000)
      ["comment"]=>
      string(5) "sabre"
    }
    [6]=>
    array(3) {
      ["id"]=>
      int(12399)
      ["chance"]=>
      int(10000)
      ["comment"]=>
      string(23) "Girlish Hair Decoration"
    }
    [7]=>
    array(3) {
      ["id"]=>
      int(2050)
      ["chance"]=>
      int(1005)
      ["comment"]=>
      string(5) "torch"
    }
    [8]=>
    array(3) {
      ["id"]=>
      int(2125)
      ["chance"]=>
      int(287)
      ["comment"]=>
      string(16) "crystal necklace"
    }
    [9]=>
    array(3) {
      ["id"]=>
      int(2147)
      ["chance"]=>
      int(161)
      ["comment"]=>
      string(10) "small ruby"
    }
  }
}
```