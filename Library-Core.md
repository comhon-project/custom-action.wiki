# Library Core

## Model Resolver

A callable action class must be interfaced with the database and the Customization API, so we need to perform a mapping to avoid disclosing the PHP class to API consumers. The Model Resolver is made for that.

## Catalogs

## Manual Actions Catalog

Manual Actions Catalog is a simple list of manual actions that may be configured through Customization API.

To configure Manual Actions Catalog you should define a singleton within your `AppServiceProvider` in the `register` function.

```php
    $this->app->singleton(ManualActionTypeCatalog::class, function ($app) {
        return new ManualActionTypeCatalog([
            'send-welcome-mail',
            // ...
        ]);
    });
```

## Events Catalog

Events Catalog is a simple list of events that may be used through Customization API to configure event actions.

To configure Event Catalog you should define a singleton within your `AppServiceProvider` in the `register` function.

```php
    $this->app->singleton(EventCatalog::class, function ($app) {
        return new EventCatalog([
            'user-registered',
            // ...
        ]);
    });
```