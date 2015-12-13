The App object exposes and forwards the `get`, `post` and `when` methods to its `$this->router()` method for shorthand route creation.

```php
$app->get('user/:name', function($Params) {
  echo $Params->name;
});
```