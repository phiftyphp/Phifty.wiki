Welcome to the Phifty wiki!

[[Getting Started]]

Generators
----------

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

