See [Installing Composer](https://github.com/tipsyphp/tipsy/wiki/Installing-Composer) if you have not already installed composer.

Run the following command:
```php
composer require tipsyphp/tipsy --prefer-dist
```

Or omit the `--prefer-dist` if you want to get the `tests` directory as well.

If you prefer you can add it directly to your composer.json file and then run `composer install`

```javascript
"require": {
	"tipsyphp/tipsy": "dev-master"
}
```

---

Include Tipsy using composer's autoload
```php
require_once __DIR__ . '/../vendor/autoload.php';
use Tipsy\Tipsy;
```

Read [Server Config](https://github.com/tipsyphp/tipsy/wiki/Server-Config) for more info on how to setup your web server.