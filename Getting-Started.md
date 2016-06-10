### Setting up configuration

Create composer.json config in your project:

```
{
    "name": "app-name",
    "require": {
        "php": ">=5.4.0",
        "corneltek/phifty": "3.0.x-dev"
    }
}
```

Run `composer install` to install the dependencies:

```
composer install --prefer-source
```

Edit the configuration files under `config`:

```
vim config/database.yml
vim config/framework.yml
```

Run bootstrap command to compile the bootstrap script:

    php vendor/bin/phifty bootstrap

Run asset command to install asset files into the webroot directory:

    php vendor/bin/phifty asset --link



### Configuring HTTP server configuration

Phifty framework provides a simple command helps you configure the web server, if you're using nginx, you can simply run:

    php bin/phifty server-config --nginx

If you prefer apache2, you can run:

    php bin/phifty server-config --apache2


By default, `server-config` command automatically detect your fastcgi listening socket by parsing your php-fpm config file,
to override the socket setting, you can pass a `fastcgi` option:

    php bin/phifty server-config --nginx --fastcgi localhost:9001



To set up your nginx virtual host to webroot directory manually, here is the sample config file:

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

```
# fastcgi_split_path_info ^((?U).+\.php)(/?.+)$;
fastcgi_split_path_info ^(.+\.php)(/.*)$;
fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;
fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  PATH_INFO          $fastcgi_path_info;
fastcgi_index  index.php;
# fastcgi_pass unix:/var/run/php5-fpm.sock;
fastcgi_pass 127.0.0.1:9000;
```



