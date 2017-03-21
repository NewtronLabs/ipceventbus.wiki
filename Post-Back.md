# Post Back

After you have connected to another process using the `connector.startConnection()` you may post back directly to that process. 

```java
@Override
public void onConnected(IIpcEventBusConnector connector)
{
    connector.postBack(new ExampleEvent());
}
```

If the other process is listing to post backs then it will receive the event. The way to register for post backs is:

```java
IpcEventBus.getInstance().registerPostBackObserver(this);
```