Routes accept params similar to [Express Routes](http://expressjs.com/en/4x/api.html#req).

```php
$tipsy->router()->when('user/:name', function($Params) {
	echo $Params->name;
});
```

[Route Aliases](https://github.com/tipsyphp/tipsy/wiki/Route-Aliases) map params based on the Param Name

```php
$tipsy->router()->alias('group/:project/user/:name', 'user/:name');
```