#### Options
The parser implementation (`pandaac\Exporter\Parsers\Groups` in this case) has no options.

#### Example
```php
use pandaac\Exporter\Exporter;
use pandaac\Exporter\Parsers\Groups;

try {

  $groups = new Exporter(
    './data/XML/groups.xml',
    new Groups
  );

  $response = $groups->export();

} catch (Exception $e) {
  // Log errors...
}
```

The `export()` method returns a `Illuminate\Support\Collection` object, please refer to its [documentation](https://laravel.com/docs/5.2/collections). If you would prefer a JSON or an array response however, you may do as follows...

```php
$response = $groups->export()->toJson();
```
```php
$response = $groups->export()->toArray();
```

#### Example output (JSON)
```json
[
  {
    "id": 1,
    "name": "player",
    "flags": 0,
    "access": 0,
    "maxdepotitems": 0,
    "maxvipentries": 0
  },
  {
    "id": 2,
    "name": "gamemaster",
    "flags": 137438953471,
    "access": 1,
    "maxdepotitems": 0,
    "maxvipentries": 200
  },
  {
    "id": 3,
    "name": "god",
    "flags": 272730398714,
    "access": 1,
    "maxdepotitems": 0,
    "maxvipentries": 200
  },

  ...
]
```