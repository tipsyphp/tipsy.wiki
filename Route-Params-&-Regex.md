Routes accept params similar to [Express Routes](http://expressjs.com/en/4x/api.html#req).

```php
$tipsy->router()->when('user/:name', function($Params) {
	echo $Params->name;
});
```
[[Route Aliases|Route-Aliases]] map params based on the Param Name

```php
$tipsy->router()->alias('group/:project/user/:name', 'user/:name');
```


---

Routes can also accept a full regex. When a regex is used, params is an array of matches.

```php
$tipsy->router()->when('/^api\/user\/(.*)\/details$/i', function($Params) {
	echo $Params[1]; // the user name of the service
});
```

Regex is especially useful when catching files that need to render.

```php
$tipsy->router()->when('/\.scss$/i', function($Request) {
	echo $Request->path(); // the requested file
});
```