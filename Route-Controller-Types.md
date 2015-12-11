Route controllers can be closures (functions), class names, controllers, class instances, arrays or anonymous classes.

##### Closure Function
```php
$tipsy->router()
	->when('/about', function() {
		echo 'This is us!';
	});
```

##### Class Name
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

##### Controller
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

##### Class Instance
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


##### Anonymous Class
```php
$tipsy->router()
	->when('some/page', new class() extends Tipsy\Controller {
		public function init() {
			echo 'Page';
		}
	});
```

---

##### Defining using an array
You can create the route using an array to allow further customization, including multiple comma separated methods.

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
