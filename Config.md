Tipsy accesses much of its configuration from a single config object



## Accessing config

#### Base object
```php
var_dump($tipsy->config());
```

#### Database hostname
```php
echo $tipsy->config()->db->host;
```

## Setting the config

You can set the config in a config file, multiple config files, or at any point durring execution.

#### Execution
```php
$tipsy->config(['view' => [
	'path' => 'views',
	'layout' => 'awesome-layout'
]]);
```

```php
// Tell tipsy to read the config file
$tipsy->config('config.ini');
```

```ini
; File located at config.ini
[db]
host=localhost

[view]
path=views
```


