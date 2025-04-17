# Actions Triggered From Events

## Custom Event

Actions can be triggered when [events](https://laravel.com/docs/master/events) are dispatched. To define an event that can trigger custom actions, the event must implement interface `CustomEventInterface`. You will  have to implements the function `getAllowedActions` that must return actions that can be triggered from the event.

```php
namespace App\Events;

use App\Models\User;
use App\Actions\CustomActions\NotifyAdmin;
use Comhon\CustomAction\Contracts\CustomEventInterface;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class UserRegistered implements CustomEventInterface
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public function __construct(public User $user) {}

    public static function getAllowedActions(): array
    {
        return [
            NotifyAdmin::class,
        ];
    }
}
```

## Event Action

To define an action that can be triggered by an event, the action must implement interface `CustomActionInterface` and `CallableFromEventInterface`. The action should use the trait `CallableFromEventTrait` which provides functions to interact with [context](Context) and [settings](Settings). As Manual actions, you will have to implements `getSettingsSchema` and `getLocalizedSettingsSchema`.

### Generation Action

To quickly generate event action, you should use the `custom-action:generate` Artisan commands:

```bash
php artisan custom-action:generate NotifyAdmin --callable=from-event
```

It will generate the following class : 

```php
namespace App\Actions\CustomActions;

use Comhon\CustomAction\Actions\CallableFromEventTrait;
use Comhon\CustomAction\Actions\InteractWithContextTrait;
use Comhon\CustomAction\Actions\InteractWithSettingsTrait;
use Comhon\CustomAction\Contracts\CallableFromEventInterface;
use Comhon\CustomAction\Contracts\CustomActionInterface;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class NotifyAdmin implements CustomActionInterface, CallableFromEventInterface
{
    use Dispatchable,
        Queueable,
        InteractsWithQueue,
        SerializesModels,
        InteractWithContextTrait,
        InteractWithSettingsTrait,
        CallableFromEventTrait;

    public static function getSettingsSchema(?string $eventClassContext = null): array
    {
        return [];
    }

    public static function getLocalizedSettingsSchema(?string $eventClassContext = null): array
    {
        return [];
    }

    public function handle()
    {
        return;
    }
}
```

The generated class provides helpful traits to interact with [context](Context) and [settings](Settings).

### Expose Context

To expose the [context](Context) of the action through the Customization API, the action must implement the interface `ExposeContextInterface`.