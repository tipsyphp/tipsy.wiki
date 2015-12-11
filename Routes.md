The router supports any amount of routes, methods, and can be chained. A route controller can be a closure function, class name, tipsy controller, class instance, or anonymous class. See [Controller Types](https://github.com/tipsyphp/tipsy/wiki/Route-Controller-Types) for more information.

### Router methods


##### When
Accepts 2 parameters: **route** and **controller**. Used for defining a route that matches any method.

```php
$tipsy->router()->when('hello',function() {
	echo 'World';
});
```

##### Home
Accepts 1 parameter: **controller**. Used for specifying the home page. This is equivalent to specifying an empty `''` or `'/'` when method.

```php
$tipsy->router()->home(function() {
	echo 'Honey, Im home!';
});
```

##### Get, Post, Put, Delete, or other methods
Accepts 2 parameters: **route** and **controller**. Used for defining a route with a specific method. You can use absolutely any method. Even made up ones.

```php
$tipsy->router()->post(function() {
	echo 'Yay! Posting stuff!';
});
$tipsy->router()->bacon(function() {
	echo 'This is a bacon method!';
});
```

##### Otherwise
Accepts  parameter: **controller**. If no match is found, the otherwise function will be called. Used for default, or 404 pages.

```php
$tipsy->router()->otherwise(function() {
	echo '404';
});
```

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
