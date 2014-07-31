Tipsy does not come with a complicated tempting engine. All templates are PHTML. It supports a single layout file as well as cascading include directories.

## Examples

#### Single view with no layout

```php
// Set the path of the view
$tipsy->config(['view' => [
	'path' => 'views'
]]);

// Set up the router
$tipsy->router()
	->when('/', function($View, $Scope) {
		$Scope->user = 'Devin';
		$View->display('home');
	});
```

```phtml
<?/* view located in views/home.phtml */?>
Welcome <b><?=$user?></b>!
```