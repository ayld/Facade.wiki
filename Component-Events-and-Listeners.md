#### Overview

Some Facade components (the ones implementing `ListenableComponent`) send notifications while working. These are generally of type `ComponentEvent`.

They can be categorized as 'operation start' and 'operation end' events, where each component has it's own subtype start/end events.

Each event currently contains only a message (specific to the event) and the class object of the event producer.

There are currently 3 components that produce events:

1. **The ClassDependencyResolver** (`ManualBinaryParseClassDependencyResolver`)
   * `ClassDependencyResolutionStartEvent`
   * `ClassDependencyResolutionEndEvent`
2. **The SourceDependencyResolver** (`ManualParseSourceDependencyResolver`)
   * `ClassDependencyResolutionStartEvent`
   * `ClassDependencyResolutionEndEvent`
3. **The JarExploder** (`ManualJarExploder`)
   * `JarExtractionStartEvent`

#### Listeners

Listeners are used to subscribe to an event. They can be defined absolutely anywhere as long as the listener method is annotated with `Subscribe`.

The `ListenerRegistrar` can be used to register a listener.

```java
ListenerRegistrar.listeners(new Object() {

    @Subscribe
    public void listenOnStart(ClassDependencyResolutionStartEvent e) {
        System.out.println("Class dependency resolution was started by " + e.sender());
    }

    @Subscribe
    public void listenOnEnd(ClassDependencyResolutionEndEvent e) {
        System.out.println("Class dependency resolution done.");
    }
}).register();
```

#### Event Hierarchy

Events inherit each other making it possible to listen for more than one with a single subscription.

For example you can listen to all starting events by subscribing to `OperationStartEvent` like this

```java
ListenerRegistrar.listeners(new Object() {

    @Subscribe
    public void listenForAllStartEvents(OperationStartEvent e) {
        System.out.println(e.sender() + " has started doing: " + e.getMessage());
    }
}).register();
```

This will be called every time any component begins operation. The same is valid for end events.
This goes so far that you can actually listen for `java.lang.Object`, this is not recommended however since you would probably receive much redundant information (much like setting a logger to TRACE).

More info on how this is done can be found [at the Guava EventBus page](http://code.google.com/p/guava-libraries/wiki/EventBusExplained).

Here is the complete hierarchy currently:

* `Object`
    * `ComponentEvent`
        * `OperationStartEvent`
            * `ClassDependencyResolutionStartEvent`
            * `JarExtractionStartEvent`
            * `SourceDependencyResolutionStartEvent`
        * `OperationEndEvent`
            * `ClassDependencyResolutionEndEvent`
            * `SourceDependencyResolutionEndEvent`