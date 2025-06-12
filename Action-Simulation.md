# Action Simulation

When defining [settings](Settings), it can be difficult to ensure they are configured correctly. While the settings may be valid, the resulting behavior might differ from what is expected. A preview of the outcome is often desirable before the action is executed for real. To achieve this, the action can be simulated and its result observed.

## Prerequisite

Before running a simulation, a fake context for the action and the way the simulation should be handled must be defined.

### Fake context

Actions that implement `CustomActionInterface` and events that implement `CustomEventInterface` can be faked depending if the action is a manual action or an action triggered from event (event action).

-   for manual action you will have to fake the action
-   for event action you will have to fake the event

By "faking" the context, we mean instantiating an action or event by injecting fake data into the object as its [context](Context). To do so, the class must implements the interface `FakableInterface` and you will have to implements the static method `fake`.

```php
    public function __construct(public MyContextObjet $myContextObjet){}

    public static function fake(): static
    {
        return new static(MyContextObjet::factory()->make());
    }
```

As you can see in the example, you can use [factories](https://laravel.com/docs/master/eloquent-factories) to easily create fake data.
When faking data, the database should not be modified, only temporary data should be instantiated.

**Note:** The entire simulation process is performed within a database transaction to prevent any permanent changes. Therefore, you can still apply changes to the database, any changes will be rolled back.

### Define the simulation

To mark an action as simulatable, the custom action class must implement the interface `SimulatableInterface` and you will have to implement the method `simulate`. Note that dependencies can be type-hinted on the `simulate` method. These dependencies are automatically injected by the Laravel [service container](https://laravel.com/docs/master/container).

Obviously, the simulate method should use all or almost all the code that is used when the action is actually handled, otherwise, the simulation would be pointless. 

```php
    public function simulate(MyInjectedDependency $dependency)
    {
        $model = $this->doMagic($dependency->getMagic());
        return $model->toArray();
    }

    public function handle(MyInjectedDependency $dependency)
    {
        $model = $this->doMagic($dependency->getMagic());
        $model->save();
    }
```

The return value of the `simulate` method will be sent as the API response.

## Execute the simulation

The customization API allows the consumer to simulate an action, they just have to call either :

-   [POST /manual-actions/{type}/simulate](Customization-API#post-manual-actionstypesimulate)
-   [POST /event-actions/{id}/simulate](Customization-API#post-event-actionsidsimulate)

When one of these routes is called, settings can be sent in the request body to be used when handling the action instead of those stored in the database.

On the client side, it can be determined that an action is simulatable when retrieving the action schema through the `simulatable` return property.  
-   [GET /actions/{type}/schema](Customization-API#get-actionstypeschema)