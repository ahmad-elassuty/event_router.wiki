`EventRouter` allows you to configure how your events are delivered to their destinations. `EventRouter` currently supports two different delivery adapters:

## Sync (default)

Sync is the default delivery adapter because it does not require any dependencies. It will block the current thread, till all destinations perform their logic.

(Non-Atomic) If any of the destinations raised an exception, the event won't be delivered to the remaining destinations, and the ones that already processed won't be rolled-back. 

## [Sidekiq](https://github.com/mperham/sidekiq)

Sidekiq adapter is for asynchronously processing your event destinations.

(Isolated Destinations) `EventRouter` will schedule one worker per each event destination. So if any of the destinations failed at process time, they won't affect the other destinations.

For configurations please check, [change delivery adapter](https://github.com/ahmad-elassuty/event_router/wiki/Configurations#change-delivery-adapter)

## Define your custom adapter

It is easy to add a new adapter for the backend of your choice. `EventRouter` will support more backends, e.g [Sneakers](https://github.com/jondot/sneakers).

To add your own custom adapter:

- create a new class that inherits from `EventRouter::DeliveryAdapters::Base`

```ruby
class SidekiqDeliveryAdapter < EventRouter::DeliveryAdapters::Base; end
```

- Define `deliver` method that should accept an event.

- Define `deliver_async` method that should accept an event and deliver it to its destinations without blocking the current thread.

- Register your adapter as explained in the [Configurations Wiki](https://github.com/ahmad-elassuty/event_router/wiki/Configurations)

You can check Sidekiq adapter implementation [here](https://github.com/ahmad-elassuty/event_router/blob/master/lib/event_router/delivery_adapters/sidekiq.rb).