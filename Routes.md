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
The router supports any amount of routes, methods, and can be chained.

#### When
Used for defining a route with any method.

```php
$tipsy->router()->when(function() {
	echo 'Hello';
});
```

#### Get, Post, Put, Delete, or other methods
Used for defining a route with a specific method. You can use absolutely any method. Even made up ones.

```php
$tipsy->router()->post(function() {
	echo 'Yay! Stuff!';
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

#### Route as array
You can create the route using an array to allow further customization.
```php
$tipsy->router()
	->when([
		'route' => 'update',
		'method' => 'post,put',
		'controller' => function() {
			echo 'Updating content...';
		}
	]);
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


## Parameters and Route Params

## Dependency Injection
Tipsy allows easy reference of a bunch of different objects and models used within itself.


#### Class reference
```php
$this->tip->model('User', [
	sup => function() {
		return 'Sup '.$this->user;
	}
]);

$tipsy->router()
	->when('user', function($User) {
		echo $User->sup();
	});
```

```php
$t->router()
  ->when('/', function($Scope, $View) {
    $Scope->user = 'Devin';
    $View->display('home');
  });
```