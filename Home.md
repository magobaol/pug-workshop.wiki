#PhpUnit

_Composer_

    composer require phpunit/phpunit
    
#Uuid

_Composer_

    composer require ramsey/uuid 

#Json (FosRestBundle)

_Composer_
    
    composer require friendsofsymfony/rest-bundle
    
_AppKernel.php_

    new \FOS\RestBundle\FOSRestBundle(),
    
_config.yml_

```
framework:
    serializer:      { enable_annotations: true }
```

#Doctrine migrations and mapping

_Composer_

    composer require doctrine/doctrine-migrations-bundle "^1.0"

_AppKernel.php_

    new Doctrine\Bundle\MigrationsBundle\DoctrineMigrationsBundle(),
    
_config.yml_

```
doctrine:
    orm:
        auto_generate_proxy_classes: "%kernel.debug%"
        naming_strategy: doctrine.orm.naming_strategy.underscore
        auto_mapping: false
        mappings:
          bike_sharing.booking:
            type: yml
            dir: '%kernel.root_dir%/../src/AppBundle/Resources/config/doctrine/Booking'
            is_bundle: false
            prefix: BikeSharing\Booking\Entity
            alias: AppBooking
```    
    
#SimpleBus

_Composer_

```
composer require simple-bus/message-bus
composer require simple-bus/symfony-bridge
```

_AppKernel.php_

```
new SimpleBus\SymfonyBridge\SimpleBusCommandBusBundle(),
new SimpleBus\SymfonyBridge\SimpleBusEventBusBundle(),
```
----
###Vendor tutti insieme

_Composer require_   

```
composer require phpunit/phpunit && composer require friendsofsymfony/rest-bundle && composer require ramsey/uuid && composer require simple-bus/message-bus && composer require simple-bus/symfony-bridge && composer require doctrine/doctrine-migrations-bundle "^1.0"
```

_AppKernel.php_

```
new Doctrine\Bundle\MigrationsBundle\DoctrineMigrationsBundle(),
new \FOS\RestBundle\FOSRestBundle(),
new SimpleBus\SymfonyBridge\SimpleBusCommandBusBundle(),
new SimpleBus\SymfonyBridge\SimpleBusEventBusBundle(),
````

