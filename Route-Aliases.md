Aliases allow you to map one or multiple existing routes to new routes


```php
$tipsy->router()
	->when('item/edit/:id', function($Params) {
		echo $Params->id;
	})
	->alias('item/:id/edit', 'item/edit/:id');
$tipsy->run();
```

When requesting **item/1/edit** it will echo **1**.