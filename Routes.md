##### Methods
The router supports any amount of routes, methods, and can be chained.

```php
$tipsy->router()->get('hello', function() {
	echo 'World';
});
```

See [Route Methods](https://github.com/tipsyphp/tipsy/wiki/Route-Methods) for more information.

---

##### Controllers
A route controller can be a closure function, class name, tipsy controller, class instance, or anonymous class.

```php
$tipsy->router()->when('some/page', new class() extends Tipsy\Controller {
	public function init() {
		echo 'Page';
	}
});
```

See [Controller Types](https://github.com/tipsyphp/tipsy/wiki/Route-Controller-Types) for more information.

---

### Method Chaining
The router methods return the router object to allow chaining.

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


---

### Defining using an array
If the first argument of `when` is an array you can create more customized routes, including multiple comma separated methods.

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

---

### Other ways to do things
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

---

### Routing URLs
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. 

For more information on how to set up routing, see [Server Config](https://github.com/tipsyphp/tipsy/wiki/Server-Config)
