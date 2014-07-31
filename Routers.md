Routes can be closures, classes, or class instances. 

#### Closures


#### Default, or 404 page
```php
$tipsy->router()->otherwise(function() {
  echo '404';
});
```

#### Chaining
```php
$tipsy->router()
  ->when('home', function() {
  })
  ->when('user/:id', function($Params) {
    echo $Params['id'];
  })
  ->otherwise(function() {
    echo '404';
  });
```


```php
$t->router()
  ->when('/', function($Scope, $View) {
    $Scope->user = 'Devin';
    $View->display('home');
  });
```