# Bindings

BINDINGS SCOPER, FINDER, VALIDATOR

## What are Bindings

Bindings are most commonly defined by values injected into an instance of an action or an event. They can also be hardcoded values within an action or an event. If you want to use bindings with an action or an event, it must implements `HasBindingsInterface`.

You will have to implement two functions:  
* A static function `getBindingSchema` that exposes what your bindings are made of (The returned array MUST follow Laravel's [validation](https://laravel.com/docs/master/validation) logic).
* A function `getBindingValues` that returns values matching the defined binding schema for a specific instance. 

### Action bindings

For example, if your application have a manual action called `SendWelcomeEmail` that sends an email to a newly registered user, you will likely inject the user into your action to define the email recipient. So, the user might be used as a binding.

```php
use Comhon\CustomAction\Contracts\CustomActionInterface;
use Comhon\CustomAction\Contracts\HasBindingsInterface;

class SendWelcomeEmail implements CustomActionInterface, HasBindingsInterface
{
    public function __construct(private User $user, private string $url) {}

    public static function getBindingSchema(): array
    {
        return [
            'user.name' => 'required|string',
            'user.email' => 'required|email',
            'url' => 'url',
            'my_action_value' => 'string',
        ];
    }
    
    public function getBindingValues(): array
    {
        return [
            // you can return objects in bindings.
            // in this case, the user model must contain at least name and email properties
            'user' => $this->user,
            'url' => $this->url,
            'my_action_value' => 'my harcoded value',
        ];
    }
}
```

### Event bindings

For example, if your application have an event called `RegisteredUser`, you will likely inject the user into this event to define the email recipient. So, the user might be used as a binding.

```php
use Comhon\CustomAction\Contracts\CustomEventInterface;
use Comhon\CustomAction\Contracts\HasBindingsInterface;

class RegisteredUser implements CustomEventInterface, HasBindingsInterface
{
    public function __construct(private User $user, private string $url) {}

    public static function getBindingSchema(): array
    {
        return [
            'user.name' => 'required|string',
            'user.email' => 'required|email',
            'url' => 'url',
            'my_event_value' => 'string',
        ];
    }
    
    public function getBindingValues(): array
    {
        return [
            // you can return only wanted values.
            'user' => [
                'name' => $this->user->name,
                'email' => $this->user->email,
            ],
            'url' => $this->url,
            'my_event_value' => 'my harcoded value',
        ];
    }
}
```

## Purposes of Bindings

### Inject values into settings

For Example your application have an action that send an email, and in the settings of this action, you can customize the email content with an HTML template. It would be nice to have variable substitution. Something like : 

```php
<h1>Welcome {{ user.name }}</h1>
<p>You have been registered on our platform. Please click the link below.</p>
<a href="{{ url }}" target="_blank">Click here</a>
```

The method `getBindingSchema` will expose, through the Customization API, which values can be used and what they are. This makes it easy to define settings with variable substitution.

### Determine which scoped settings to choose

As we have seen [here](Settings#scoped-settings), you can defined scoped settings that are selected according to the bindings.

For example, inside an action, if you define a binding like
```php
    public static function getBindingSchema(): array
    {
        return [
            // ...
            'user.is_vip' => 'required|boolean',
            // ...
        ];
    }
    
    public function getBindingValues(): array
    {
        return [
            // ...
            'user' => $this->user, // must contains at least is_vip property
            // ...
        ];
    }
```

You may define a scoped setting with the following scope : 
```json
{
    "user.is_vip": true
}
```

Within the action, if you call `$this->getSetting()` and if the user is a VIP for the current action instance, the scoped settings with `"user.is_vip": true` will be selected.

### Determine which event listener to execute (for event actions)

As we have seen here (TODO), you can define event listeners that are executed according to the bindings.

For example, inside an event, if you define a binding like
```php
    public static function getBindingSchema(): array
    {
        return [
            // ...
            'user.is_vip' => 'required|boolean',
            // ...
        ];
    }
    
    public function getBindingValues(): array
    {
        return [
            // ...
            'user' => $this->user, // must contains at least is_vip property
            // ...
        ];
    }
```

You may define an event listener with the following scope : 
```json
{
    "user.is_vip": true
}
```
An event listener with the previous scope will be executed only if the event instance has a VIP user.

### Interact with Bindings  

In an action, you may need to interact with bindings, such as applying variable substitution in action settings. To retrieve all binding values defined in the action and potentially in the event (if the action is triggered by an event), you should use the `getAllBindings` method.  

When calling this method:  
* Translations may be automatically injected into the returned array (see the following chapter).  
* Bindings may be validated to prevent the use of invalid data or leakage of sensitive information.  

### Translatable bindings

You can define bindings as translatable. To do so, your action or event must implement the `HasTranslatableBindingsInterface`. You also need to implement the `getTranslatableBindings` method, which should return a list of all bindings that should be translatable.  

Each key must be a binding and each value can be a string or a callback.

```php

    public static function getTranslatableBindings(): array
    {
        return [
            'user.civility' => '',
            'user.preferred_week_day' => 'days.',
            'user.nationalities.*.name' => 'nationalities.',
            'user.validated' => fn ($value, $locale) => match ($value) {
                true => $locale == 'fr' ? 'oui' : 'yes',
                false => $locale == 'fr' ? 'non' : 'no',
            },
        ];
    }
```

If a string is defined as value, it will be used as prefix to find the translation using Laravel [localization](https://laravel.com/docs/master/localization).

To have a better insight, let's see some examples : 
* `'user.civility' => ''`
  * if the corresponding binding value is `mr` the translation will be found using `__('mr')`
  * if the corresponding binding value is `ms` the translation will be found using `__('ms')`
* `'user.preferred_week_day' => 'days.'`
  * if the corresponding binding value is `1` the translation will be found using `__('days.1')`
  * if the corresponding binding value is `7` the translation will be found using `__('days.7')`
* `'user.nationalities.*.name' => 'nationalities.'`
  * the previous method to find translation will be used automatically for each nationalities

To access the bindings translation, you will have to call the function `translate()` on a translated binding obtained via `getAllBindings`.

```php
// in your action
$bindings = $this->getAllBindings(true, true);

// raw value
$raw = $bindings['user']['civility']->value;

App::setLocale('en');
$translated = $bindings['user']['civility']->translate();

// with the same instance, you can get the translation from another locale
App::setLocale('fr');
$translated = $bindings['user']['civility']->translate();

$first = $bindings['user']['nationalities'][0]['name']->translate() ?? null;
$second = $bindings['user']['nationalities'][1]['name']->translate() ?? null;
```