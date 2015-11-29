See [Installing Composer](https://github.com/arzynik/tipsy/wiki/Installing-Composer) if you have not already installed composer.

Run the following command:
```sh
composer require arzynik/tipsy
```

Or if you prefer you can add it directly to your composer.json file and then run `composer install`

```javascript
"require": {
	"arzynik/tipsy": "dev-master"
}
```

Include Tipsy using composer's autoload
```php
require_once __DIR__ . '/../vendor/autoload.php';
use Tipsy\Tipsy;
```
---

## PHP Short Tags

If you are using templates, I highly recommend enabling PHP short tags. It will save you lots of time when working with variables. For more information, see [phtml](https://github.com/arzynik/Tipsy/wiki/phtml).

To enable short tags, add the following line to your **php.ini**
```ini
short_open_tag = On
```

Or you can add it using an Apache **.htaccess**
```
php_value short_open_tag On
```



## Apache Mod Rewrite
Tipsy will either read your `$_SERVER['REQUEST_URI']`, or a `$_REQUEST['__url']` variable. In order to tell Apache to forward all pages to your index file, create a **.htaccess** file.


```apache
RewriteEngine on
RewriteCond %{REQUEST_FILENAME}		!-f
RewriteCond %{REQUEST_FILENAME}		!-d
RewriteRule ^(.*)					index.php?__url=$1 [L,QSA]
```
