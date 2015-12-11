### Router methods
The router supports any amount of routes, methods, and can be chained.

##### When
Used for defining a route with any method.

```php
$tipsy->router()->when('hello',function() {
	echo 'World';
});
```

##### Home
Used for specifying the default page. This is equivalent to specifying an empty `''` or `'/'` when method.

```php
$tipsy->router()->home(function() {
	echo 'Honey, Im home!';
});
```

##### Get, Post, Put, Delete, or other methods
Used for defining a route with a specific method. You can use absolutely any method. Even made up ones.

```php
$tipsy->router()->post(function() {
	echo 'Yay! Posting stuff!';
});
$tipsy->router()->bacon(function() {
	echo 'This is a bacon method!';
});
```

##### Otherwise
If no match is found, the otherwise function will be called. Used for default, or 404 pages.

```php
$tipsy->router()->otherwise(function() {
	echo '404';
});
```

---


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

### Many ways to do things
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



### Routing URLs
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. 

For more information on how to set up routing, see [Server Config](https://github.com/tipsyphp/tipsy/wiki/Server-Config)
