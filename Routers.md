Route controllers can be closures, classes, or class instances. 

#### Basic Closure
```php
$tipsy->router()
	->when('/about', function() {
		echo 'This is us!';
	});
```


#### Class Route
```php
// Define the Class
class ClassController extends Tipsy\Controller {
	public function init() {
		echo 'This is a class';
	}
}

// Set the route
$tipsy->router()
	->when('about', [
		'controller' => 'LibraryController'
	]);
```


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