## Install Using Composer
Install Composer if you haven't already. Composer is a really easy to use PHP dependency & package management tool. I prefer to install globally so you can use the command **composer** from anywhere in your terminal.

**On OSX**
```sh
cd /usr/local/bin
curl -sS https://getcomposer.org/installer | php
mv composer.phar composer
```

Everyone else can [Download Composer](https://getcomposer.org/) here, and [Read how to install](https://getcomposer.org/doc/00-intro.md#using-the-installer).

##### Add tipsy to your composer.json
```javascript
"require": {
	"arzynik/tipsy": "dev-master"
}
```

##### Run the composer install command
```sh
composer install
```

This will automagicly install Tipsy and the autoload dependency if you need it.

##### Add composer's autoloader to your bootloader or main file
```php
require_once __DIR__ . '/../vendor/autoload.php';
use Tipsy\Tipsy;
```

## Manual Installation
Download and copy [Tipsy.php](https://github.com/arzynik/Tipsy/blob/master/src/Tipsy/Tipsy.php) to your library path.

Add the below line to your bootloader or main file.
```php
require_once 'Tipsy.php';
```