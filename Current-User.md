```php
use Phifty\Security\CurrentUser;

$currentUser = new CurrentUser;

$currentUser = new CurrentUser([
    'session_prefix' => '_app_',
    'model_class' => 'UserBundle\Model\User',
]);
```