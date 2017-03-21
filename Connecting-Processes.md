The interface `IIpcEventBusConnectionListener` must be implemented to connect one process to another. 

```java
public class Listener implements IIpcEventBusConnectionListener 
{
    public Listener() 
    {
        String targetApp = "com.packagename";

        IIpcEventBusConnector connector =
            ConnectorFactory.getInstance().buildConnector(context, this, targetApp);

        connector.startConnection();
    }

    @Override
    public void onConnected(IIpcEventBusConnector connector) 
    {
        
    }

    @Override
    public void onDisconnected(IIpcEventBusConnector connector) 
    {

    }
}
```

## Initiating the Connection.

To initiate the connection you must make a call to the `ConnectorFactory` to build a connector. 

```java
ConnectorFactory.getInstance().buildConnector(context, this, targetApp);
```

For one process to connect to another you must provide the Package Name. 

```java
String targetApp = "com.packagename";
```

Then using the Connector's `startConnection()` should be called.

```java
connector.startConnection();
```

            

## Callbacks

```java
onConnected()
```

This method will be called when the connection has been established to the other app.

```java
onDisconnected()
```

This method will be called the connection to the other app has been lost. Any process/app specific clean up must be done here.