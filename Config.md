Tipsy accesses much of its configuration from a single config object



## Accessing config

#### Base object
```php
var_dump($tipsy->config());
```

#### Database hostname
```php
echo $tipsy->config()['db']['host'];
```

---

## Setting the config

You can set the config in a config file, multiple config files, or at any point during execution.

#### Execution
```php
$tipsy->config(['view' => [
	'path' => 'views',
	'layout' => 'awesome-layout'
]]);
```

#### Include Files
Tipsy supports both [INI](http://php.net/manual/en/function.parse-ini-file.php) and [YAML](http://yaml.org/) file formats. YML parsing requires a yml parsing library. You can install one using `symfony/yaml` from Packagist, or the `yaml_parse_file` function using [PECL](http://php.net/manual/en/yaml.installation.php).

```php
// Tell tipsy to read the config files
$tipsy->config('production.ini');
$tipsy->config('plugins.yml');

// use wildcard selectors
$tipsy->config('config/*.ini');
$tipsy->config('config/*.yml');
$tipsy->config('config/*');
```

---

## Example configs

You can combine both INI and YML and it will [Recursive Replace](http://php.net/manual/en/function.array-replace-recursive.php) the config arrays.


**In**
```yml
db:
  user: username
  pass: password
  driver: mysql

view:
  path: views
```

```ini
[db]
host=localhost

[view]
layout=default
```

**Out**
```json
{
  "db": {
    "user": "username",
    "pass": "password",
    "driver": "mysql",
    "host": "localhost"
  },
  "view": {
    "path": "views",
    "layout": "default"
  }
}
```
