> **DEPRECATED!**
>
> This wiki page has been deprecated and refers to version `1.0` of the project. Please refer to the main `README` for the latest documentation.

---

#### Options
The parser implementation (`pandaac\Exporter\Parsers\Commands` in this case) has no options.

#### Example
```php
use pandaac\Exporter\Exporter;
use pandaac\Exporter\Parsers\Commands;

try {

  $commands = new Exporter(
    './data/XML/commands.xml',
    new Commands
  );

  $response = $commands->export();

} catch (Exception $e) {
  // Log errors...
}
```

The `export()` method returns a `Illuminate\Support\Collection` object, please refer to its [documentation](https://laravel.com/docs/5.2/collections). If you would prefer a JSON or an array response however, you may do as follows...

```php
$response = $commands->export()->toJson();
```
```php
$response = $commands->export()->toArray();
```

#### Example output (JSON)
```json
[
  {
    "cmd": "/reload",
    "group": 2,
    "acctype": 5,
    "log": "yes"
  },
  {
    "cmd": "/raid",
    "group": 2,
    "acctype": 4,
    "log": "yes"
  },
  {
    "cmd": "!sellhouse",
    "group": 1,
    "acctype": 1,
    "log": "no"
  },

  ...
]
```