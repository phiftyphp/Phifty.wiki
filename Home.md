Welcome to the Phifty wiki!

- [[Getting Started]]
- [[Current User]]



Bundle
-------
Bundle classes are modules, in which you can define routes, assets, controllers, schemas.


### Creating new bundle

To create a bundle, you can use the out-of-box generator command to help you generate the structure:

    php bin/phifty new bundle ProductBundle

The default base directory of new bundles are defined by BundleService in
config/framework.yml config file. you can change the bundle load path to elsewhere if you want.

```yaml
  ....
  BundleService:
    Paths:
      - bundles
      - other_bundles
      - 3rd_party_bundles
```

After you generated the bundle class, remember to add your bundle class into `config/framework.yml` like this:

```yaml
Bundles:
  CoreBundle:
  CommonBundle:
  AdminUI:
    menuStyle: aim
  ProductBundle:
    option1: 
    option2:
    option3:
      suboption1:
      suboption2:
```

You can try to run `php main.php` to see if it loads successfully.


### Adding Controller to Bundle


To add a controller class in your bundle class, you can simply run:

    php bin/phifty new controller ProductBundle NewProductController

The above command should generate `bundles/ProductBundle/Controller/NewProductController.php` for you.


### Rendering results from Controller

open `bundles/ProductBundle/Controller/NewProductController.php`, you should see an empty controller class.

To render a JSON response, you can write:


```php
class NewProductController extends Controller
{
    public function indexAction()
    {
        return $this->toJson([ 'foo' => 'bar' ]);
    }

}
```


### Defining Routes in Bundle

To define a route for a controller class (which we just created) in your bundle
class, simply add `init` method to your bundle class, and write your routes as below:


```php
use Phifty\Bundle;
class ProductBundle extends Bundle
{
    public function init()
    {
        $this->route('/new-products'  , 'NewProductController:index');  // route to ProductBundle\Controller\NewProductController's indexAction method
    }
}
```

### Adding New Model to Bundle

Once we created ProductBundle, we will need to create our Product model:

    php bin/phifty new schema ProductBundle Product

The command above will create a file `bundles/ProductBundle/Model/ProductSchema.php`, 
The schema is defined using LazyRecord's DeclareSchema. (see `LazyRecord\Schema\DeclareSchema`)

Once you've done, you can now compile your schema to model files:

    php bin/lazy schema build -f   # -f means force build

You can then check the database difference by running the diff command:

    php bin/lazy diff

To migrate your model schema into your current database is pretty easy, simply run:

    php bin/lazy migrate automatic

The command above will convert the database difference into SQL statements
for your migration automatically.


### Adding CRUD Generator to existing model

First you need to create the CRUDHandler class for CRUD routes, you can generate the class automatically via the command below:

    php bin/phifty new crud_handler ProductBundle Product


The generated ProductCRUDHandler class will be:

```php
<?php
namespace ProductBundle;
use Phifty\Bundle;
use Phifty\Region;
use Phifty\Web\RegionPager;
use ProductBundle\Model\CategoryCollection;
use ProductBundle\Model\Category;
use ProductBundle\Model\ProductImage;
use ProductBundle\Model\ProductImageCollection;
use ProductBundle\Model\Feature;
use ProductBundle\Model\FeatureCollection;
use UseCaseBundle\Model\UseCaseCollection;
use Phifty\CollectionUtils;

class ProductCRUDHandler extends \AdminUI\CRUDHandler
{
    public $modelClass = 'ProductBundle\\Model\\Product';
    public $crudId     = 'product';
    public $templateId = 'product';
}
```

You can then mount your CRUD routes via `init()` method defined in ProductBundle class:

```php
public function init()
{
    $this->expandRoute('/bs/product',          'ProductCRUDHandler');
}
```

### Adding Assets to Bundle

The assets may be put in bundle directory, for example, here is the structure
of CRUD bundle class:

```
─ bundles
  ├── CRUD
  │   ├── Assets
  │   │   ├── phifty-crud
  │   │   └── tchooser
  │   │       ├── css
  │   │       │   └── images
  │   │       └── js
  │   ├── Controller
  │   ├── Templates
  │   │   └── widgets
```

To let phifty knows your assets, you need to add `assets()` method to your bundle class:

```php
class FooBundle
{
    public function assets() {
        return ['phifty-crud'];
    }

}
```

Then the assets will be export to `webroot/assets` directory, when you run:

    php bin/phifty asset --link

You can `ls -l webroot/assets` to see the exported assets.

To include your asset in templates, you can use `{% assets %}` directive to
where you want to include your asset files, e.g.:

    {% assets "jquery-1.10" %}

Or you can include multiple assets at one time:

    {% assets "jquery-1.10", "bootstrap-2" %}

To compile the assets into named target:

    {% assets "jquery-1.10", "bootstrap-2" as "myapp" %}
    {% assets "foo", "bar" as "subapp" %}

The asset target separates the asset compilation unit, so you don't have to
recompile all assets if you only changed one of them.

Controller
----------------


Schema
----------------



Generators
----------------
Phifty integrated GenPHP as its generator, the format below is the common generator command format:

    php bin/phifty new {type} {bundleName} {typeName}

The valid types are `bundle`, `action`, `controller`, `schema`.

`{bundleName}` is used for locating path, it will automatically find the bundle
path and create the related file for you. for example, we have MyApp bundle
class located in `applications`, and `ProductBundle` located in `bundles`,
calling generator command with `MyApp` will generate related files under
`applications/MyApp`.

### Generating Bundle Structure

The base directory for generating bundle structure is registerd from the bundle
service in `config/framework.yml`, for example:

    BundleService:
      Paths:
      - bundles

Command format:

    $ php bin/phifty new bundle {bundleName}

Examples:

    $ php bin/phifty new bundle FooBundle
    create        bundles/FooBundle/Model
    create        bundles/FooBundle/Controller
    create        bundles/FooBundle/Action
    create        bundles/FooBundle/Templates
    create        bundles/FooBundle/Assets
    create        bundles/FooBundle/Config
    create        bundles/FooBundle/Translation
    render        bundles/FooBundle/FooBundle.php
    Done




### Generating Model Schema

Command format:

    php bin/phifty new schema {bundleName} {schemaName}

Examples:

    # bin/phifty new schema MyApp Organization
    Generating applications/MyApp/Model/OrganizationSchema.php


### Generating Controllers

Command format:

    php bin/phifty new controller {bundleName} {controllerName}

Examples:

    php bin/phifty new controller MyApp IndexController # Generates MyApp\Controller\IndexController
    php bin/phifty new controller ProductBundle ProductAPIController   # Generates ProductBundle\Controller\ProductAPIController


### Generating Actions

Command format:

    php bin/phifty new action {bundleName} {actionName}

Examples:

    php bin/phifty new action ProductBundle CreateProductType   # Generates ProductBundle\Action\CreateProductTYpe
    php bin/phifty new action MyApp CreateUserRole              # Generates MyApp\Action\CreateUserRole

