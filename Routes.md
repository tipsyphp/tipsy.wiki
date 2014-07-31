## Route controller types
Route controllers can be closures, external classes, internal controllers or class instances. 

#### Closure Function
```php
$tipsy->router()
	->when('/about', function() {
		echo 'This is us!';
	});
```

#### External Class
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

#### Internal Controller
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

#### Class Instance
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


## Route methods
The router supports two methods, and can be chained.

#### When
Used for defining a route.

```php
$tipsy->router()->when(function() {
	echo 'Hello';
});
```

#### Otherwise
Used for default, or 404 pages.

```php
$tipsy->router()->otherwise(function() {
	echo '404';
});
```

#### Method Chaining
```php
$tipsy->router()
	->when('home', function() {
		echo 'Sup home boy';
	})
	->when('cats', function() {
		echo 'Every kind of cat.';
	})
	->otherwise(function() {
		echo '404';
	});
```

## Home & route aliases
Tipsy automatically removes the first forward slash so that "" and "/" are equal. As are "home" and "/home". Example:
```php
$tipsy->router()
	->when('', function() {
		echo 'Here I am';
	})
```
is the same as
```php
$tipsy->router()
	->when('/', function() {
		echo 'Here I am';
	})
```


## Parameters and 

```php
$t->router()
  ->when('/', function($Scope, $View) {
    $Scope->user = 'Devin';
    $View->display('home');
  });
```