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

Set up your nginx virtual host to webroot directory:

```
server {
    listen 80;
    server_name myapp.dev;
    index index.html index.htm index.php;
    server_name_in_redirect off;
    root /Users/c9s/work/sites/myapp/webroot;
    autoindex off;
    location / {
        if (!-e $request_filename) {
            rewrite ^(.*)$ /index.php$1 last;
        }
    }
    location ~ \.php {
        include phpfpm_params;
        include fastcgi_params;
    }
}
```

`/opt/local/etc/nginx/phpfpm_params`:
# fastcgi_split_path_info ^((?U).+\.php)(/?.+)$;
fastcgi_split_path_info ^(.+\.php)(/.*)$;
fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;
fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  PATH_INFO          $fastcgi_path_info;
fastcgi_index  index.php;
# fastcgi_pass unix:/var/run/php5-fpm.sock;
fastcgi_pass 127.0.0.1:9000;
```

```



