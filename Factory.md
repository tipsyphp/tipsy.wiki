Factory provides an in memory cache of objects with a type, key, value store system. This is enabled by default for Resource.

---

### Use with Resource

### Standalone usage

### Disabling
Disable in php
```php
$tipsy->config(['tipsy' => ['factory' => false]]);
```
or in a config file
```yml
tipsy:
  factory: false
```