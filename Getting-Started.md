Create composer.json config in your project:

```
{
    "name": "app/myapp",
    "require": {
        "php": ">=5.4.0",
        "corneltek/twig-markdown": "*",
        "corneltek/webui": "*",
        "corneltek/phifty-core": "dev-master"
    },
    "require-dev": {},
    "version": "1.0",
    "scripts": {
        "post-install-cmd": [ "Phifty\\Installer\\ComposerInstaller::postInstall" ]
    }
}
```

Run `composer install` to install the dependencies:

```
composer install
```

Edit the configuration files under `config`:

```
vim config/database.yml
vim config/framework.yml
```

Run build-conf command to compile the YAML config files into php sources:

```
php vendor/bin/phifty build-conf
```




