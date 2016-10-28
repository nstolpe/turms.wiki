The *Turms* package is a single object that provides access to constructor functions for `Message`, `Subscriber` and `Hub` objects.

### Message

The `Message` function is a factory function that returns a `Message` object. It takes an `options` object as an argument. Valid `options` are the `type`, `data`, `delay` and `recipient` values that will be used to populate the `Message` object.

The `Message` object is a container object with `type`, `data`, `delay` and `recipient` fields. Aside from `type`, all of the fields are optional, messages can be effectively sent and received without them.

+ **type:**

  A string that defines the type of the message message. It is used by the `Hub` when defining subscriptions or  routing messages to recipients.

+ **data:**

  The content of the message that can be acted on by a `Subscriber` in its `receiveMessage` method.

+ **delay:**

  The delay, in ms, that should pass before this message is sent. If not passed the message will be sent immediately.

+ **recipient:**

  A specific object that should be the only recipient of the message being sent. The recipient object should have a `receiveMessage` method and be registered with the `Hub` the message is being sent through.

### Subscriber

The `Subscriber` function is a factory function that will return a `Subscriber` object. A `Subscriber` has only one function, `receiveMessage`, which will be called by a `Hub` when a `Message` has been sent that one of its registered `Subscriber` objects listens to. `receiveMessage` calls the `action` defined in a `Hub` subscription with the `Subscriber` set as `thisArg` for the function stored in `action`.

`receiveMessage` could also be called directly on a `Subscriber`.

Since `Subscriber` doesn't do anything besides receive messages, typical usages involves extending the `Subscriber` object returned from the factory, or by adding `receiveMessage` to `obj` with `Object.assign(obj, Turms.Subscriber())`.

### Hub

A `Hub` is where most of *Turms* logic takes place. A `Subscriber` can subscribe with a `Hub` via `addSubscription`. A `subscription` object will be returned by `addSubscription`, and this can later be used to unsubscribe by passing it to `removeSubscription`.

+ **addSubscription(subscriber, messageType, action):**

  Takes a `Subscriber` object and registers it to listen for any `Message` whose `type` field corresponds to the `messageType` parameter. `action` is the callback that will be called by the `Subscriber` object's `receiveMessage` function. When called, `action` will see the `Subscriber` as `this` and takes the `Message` being sent as its argument.

  Returns the created `Subscription` object, which can be used with `[removeSubscription](#remove-subscription)`.

+ **<a name="remove-subscription">removeSubscription(subscription)</a>**

  Removes a `Subscription` from the `Hub`.

+ **sendMessage(message)**

  Sends a `Message` to all `Subscriber`s listening to `message.type`. If the `message` has `delay` it will be queued. Pass the return value of `Message(options)` or another object with the same properties.

+ **queueMessage(message)**

  Queues a `Message` to be passed to `sendMessage` after a delay defined in `message.delay`.