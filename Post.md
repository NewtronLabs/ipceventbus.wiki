An event can be posted by calling the below method.

```java
IpcEventBus.getInstance().postEvent(event);
```

Events must be of type `IEventIpc` for them to be posted.

Any process that is currently listening to the poster of this event will receive the event. 

It is important to note that a process that posts events does not necessarily have to listen for events from another process.

