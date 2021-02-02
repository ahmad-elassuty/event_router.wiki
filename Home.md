Welcome to the **EventRouter** wiki! 📚

EventRouter helps you organise your application domain events in a simple and intuitive way.

One domain event can have multiple side-effects in your system, for example sending emails, creating notifications, tasks, audit logs, event store, updating other system resources async and many more. EventRouter will help you create dedicated classes for your events, that can be consumed by multiple destinations.

---

### Content

- [Getting Started](https://github.com/ahmad-elassuty/event_router/wiki/Getting-Started)
  - [Installation](https://github.com/ahmad-elassuty/event_router/wiki/Getting-Started#-installation)
  - [Publish your first event](https://github.com/ahmad-elassuty/event_router/wiki/Getting-Started#-publish-your-first-event)
- [Configurations](https://github.com/ahmad-elassuty/event_router/wiki/Configurations)
  - [Delivery Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Configurations#change-delivery-adapter)
  - [Serializer Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Configurations#change-serializer-adapter)
- [Events and Destinations](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations)
  - [Events](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#events)
    - [Custom options](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#event-custom-options)
  - [Destinations](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#destinations)
    - [Attributes](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#destination-attributes)
    - [Custom options](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#destination-custom-options)
  - [Handlers](https://github.com/ahmad-elassuty/event_router/wiki/Events-And-Destinations#handlers)
- [Publish Events](https://github.com/ahmad-elassuty/event_router/wiki/Publish-Events)
  - [Single Event](https://github.com/ahmad-elassuty/event_router/wiki/Publish-Events#single-event)
  - [Multi Events](https://github.com/ahmad-elassuty/event_router/wiki/Publish-Events#multiple-events)
  - [Event `publish` class method](https://github.com/ahmad-elassuty/event_router/wiki/Publish-Events#one-more-way)
- [Delivery Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Delivery-Adapters)
  - [Sync](https://github.com/ahmad-elassuty/event_router/wiki/Delivery-Adapters#sync)
  - [Sidekiq](https://github.com/ahmad-elassuty/event_router/wiki/Delivery-Adapters#sidekiq)
  - [Custom Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Delivery-Adapters#define-your-custom-adapter)
- [Serializer Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Serializer-Adapters)
  - [Json](https://github.com/ahmad-elassuty/event_router/wiki/Serializer-Adapters#json)
  - [Oj](https://github.com/ahmad-elassuty/event_router/wiki/Serializer-Adapters#oj)
  - [Custom Adapters](https://github.com/ahmad-elassuty/event_router/wiki/Serializer-Adapters#define-your-custom-adapter)
- [Examples](https://github.com/ahmad-elassuty/event_router/tree/master/examples)