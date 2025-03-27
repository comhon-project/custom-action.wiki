# Settings

We saw in the *Getting Started* chapter how to add settings schema to your action. Now, let's go deeper to gain a better insight into what settings are and how they work.

Settings are stored in the database and are associated either with a manual action or an action triggered by an event (also called an **event action**). Each action can have default settings and **scoped** settings. In this chapter we will only use manual actions but settings work exactly the same with event actions.

## Action

First, an action must be created in database. Normally manual actions are automatically created when you use the Customization API to configure the action. However, for explanation purposes, we will create one using Eloquent Model.

```php
use Comhon\CustomAction\Models\ManualAction;

$action = new ManualAction();
$action->type = 'my-first-email';
$action->save();
```

Then Settings can be associated to the action.

## Default Settings

Normally, default settings are configurable through the Customization API. However, for explanation purposes, we will create one using Eloquent Model.

```php
use Comhon\CustomAction\Models\DefaultSetting;

$defaultSetting = new DefaultSetting([
    'settings' => [
        'from' => 'no-reply@my-company.com',
    ],
]);
$defaultSetting->action()->associate($action);
$defaultSetting->save();
```

## Scoped Settings

Scoped settings are settings that you want to apply only in certain situations. For example, if your application sends emails from `no-reply@my-company.com` but you want a more personal sender to send emails to your VIP customers, scoped settings are made for that!

Normally, scoped settings are configurable through the Customization API. However, for explanation purposes, we will create one using Eloquent Model.

```php
use Comhon\CustomAction\Models\DefaultSetting;

$scopedSetting = new ScopedSetting([
    'name' => 'vip-scope',
    'scope' => [
        'is_vip' => true,
    ],
    'settings' => [
        'from' => 'jane.doe@my-company.com',
    ],
]);
$scopedSetting->action()->associate($action);
$scopedSetting->save();
```

Each key of your scope must be a path to a property (using dot notation).
```
is_vip ✅
company.office.address ✅
```

Unlike default settings, you can associate as many scoped settings as you want to your action.

## Retrieve settings when handling action

In your action class, just call the method `$this->getSetting()`, it will return the default settings or a scoped settings.

```php
class SendMyFirstEmail implements CustomActionInterface
{
    use InteractWithSettingsTrait,
        CallableManually;

    public function handle()
    {
        $setting = $this->getSetting();
        // ...
    }
}
```

Note: If you want to use scoped settings, your action class must implement `HasBindingsInterface`. Indeed, the values defined in the `scope` property are compared to the bindings defined in the action class to find the right scoped settings. For more details about bindings, please see [Bindings](Bindings).

## Scoped Settings conflicts

Sometimes a called action may have bindings that match several scoped settings. By default, an exception is thrown, but you can define your own "scoped settings resolver" to give your action the chance to choose the right scope and complete successfully. To do so, you will need to define a function called `resolveScopedSettings` that must return an instance of `Illuminate\Database\Eloquent\Model\Setting`. It will be called with an array of possible settings as the first parameter.

```php
use Illuminate\Database\Eloquent\Model\Setting;

class SendMyFirstEmail implements CustomActionInterface
{
    public function resolveScopedSettings($possibleSettings): Setting
    {
        return reset($possibleSettings); // return the first setting
    }
}
```