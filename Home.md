Welcome to the Phifty wiki!

[[Getting Started]]



Bundle
-------



Defining Routes
----------------


Adding New Model
----------------


Generators
----------------
Phifty integrated GenPHP as its generator, the format below is the common generator command format:

    php bin/phifty new {type} {bundleName} {typeName}

The valid types are `action`, `controller`, `schema`.

`{bundleName}` is used for locating path, it will automatically find the bundle
path and create the related file for you. for example, we have MyApp bundle
class located in `applications`, and `ProductBundle` located in `bundles`,
calling generator command with `MyApp` will generate related files under
`applications/MyApp`.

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

