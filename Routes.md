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
$tipsy->router()->when('hello',function() {
	echo 'World';
});
```

#### Home
Used for specifying the default page

```php
$tipsy->router()->home(function() {
	echo 'Honey, Im home!';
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
	->home(function() {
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

## Route aliases
Tipsy automatically removes the first forward slash so that "about" and "/about" are the same.
Example:
```php
$tipsy->router()
	->when('about', function() {
		echo 'I am a little boy.';
	});
```
is the same as
```php
$tipsy->router()
	->when('/about', function() {
		echo 'I am a little boy.';
	});
```


## Home, and other ways to do things
Here are a few different ways to define the home page using the methods described above.

```php
$tipsy->router()
	->when('', function() {
		echo 'Here I am';
	});
```
is the same as
```php
$tipsy->router()
	->when('/', function() {
		echo 'Here I am';
	});
```
is the same as
```php
$tipsy->router()
	->home(function() {
		echo 'Here I am';
	});
```
is the same as
```php
$tipsy->router()
	->when([
		'route' => '',
		'method' => '*',
		'controller' => function() {
			echo 'Here I am';
		}
	]);
```

## Dependency Injection
Tipsy allows easy reference of a bunch of different services and models used within itself using [DI](https://docs.angularjs.org/guide/di).

#### Services
For a list of all available services, see [Services](https://github.com/arzynik/Tipsy/wiki/Services).

```php
$tipsy->router()
	->when('user/:id', function($Params, $Scope, $View) {
		$Scope->user = $Params->id;
		$View->display('home');
  });
```

#### Class reference
```php
// Define the User
$tipsy->model('User', [
	sup => function() {
		return 'Sup '.$this->user;
	}
]);

// Set the route
$tipsy->router()
	->when('user', function($User) {
		echo $User->sup();
	});
```


## Routing URLs
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. I like to route all requests using a **.htaccess** file.

```apache
allow from all

RewriteEngine on
Options +Followsymlinks -Indexes

ReWriteRule .* - [F] 

RewriteCond %{REQUEST_FILENAME}        !-f
RewriteCond %{REQUEST_FILENAME}        !-d
RewriteRule ^(.+)$                    index.php?__url=$1 [L,QSA]
```