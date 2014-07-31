#### Route controller types
Route controllers can be closures, external classes, internal controllers or class instances. 

**Closure Function**
```php
$tipsy->router()
	->when('/about', function() {
		echo 'This is us!';
	});
```


**External Class**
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

**Internal Controller**
```php
// Define the Controller
$tipsy->controller('InternalController', function() {
	echo 'This is an internal Controller';
});

// Set the route
$tipsy->router()
	->when('about', [
		'controller' => 'InternalController'
	]);
```


**Class Instance**
```php
// Define the Controller
class InstanceController extends Tipsy\Controller {
	public function init() {
		echo 'This is a instance';
	}
}

// instantiate object
$instance = new InstanceController;

// Set the route
$tipsy->router()
	->when('about', [
		'controller' => $instance
	]);
```

----


**Default, or 404 page**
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