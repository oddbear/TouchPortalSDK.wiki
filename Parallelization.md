For simple parallelization you can make a extension that executes each event on a ThreadPool thread instead.

If you want throttling you can look into `SemaphoreSlim` or similar alternatives, and get full control over the execution of your actions.

```csharp
static void Main(string[] args)
{
    var samplePlugin = new SamplePlugin();
    samplePlugin.Run();
}

public class SamplePlugin : ITouchPortalAsyncEventHandler
{
    public string PluginId => "Plugin.Id"; //Replace "Plugin.Id" with your unique id.

    private readonly ITouchPortalClient _client;

    public SamplePlugin()
    {
       var eventHandler = new TouchPortalEventHandler(this);
       
       //Static factory method TouchPortalFactory:CreateClient:
       //Optionally you can also provide a TouchPortalOptions,
       // or a loggerFactory parameter to configure the SDK
        _client = TouchPortalFactory.CreateClient(eventHandler );
    }

    public void Run()
    {
        _client.Connect();
    }
    ...
}

public interface ITouchPortalAsyncEventHandler
{
    string PluginId { get; }
    Task OnInfoEvent(InfoEvent message);
    Task OnListChangedEvent(ListChangeEvent message);
    Task OnBroadcastEvent(BroadcastEvent message);
    Task OnSettingsEvent(SettingsEvent message);
    Task OnActionEvent(ActionEvent message);
    Task OnClosedEvent(string message);
    Task OnUnhandledEvent(string jsonMessage);
}

public class TouchPortalEventHandler : ITouchPortalEventHandler
{
    private readonly ITouchPortalAsyncEventHandler _asyncEventHandler;

    string ITouchPortalEventHandler.PluginId => _asyncEventHandler.PluginId;

    public TouchPortalEventHandler(ITouchPortalAsyncEventHandler asyncEventHandler)
    {
        _asyncEventHandler = asyncEventHandler
            ?? throw new ArgumentNullException(nameof(asyncEventHandler));
    }

    async void ExecuteEvent<TMessage>(TMessage message, Func<TMessage, Task> executeEvent)
    {
        try
        {
            await Task.Run(() => executeEvent(message))
                .ConfigureAwait(false);
        }
        catch
        {
            //ignore, log or something with the exception.
        }
    }

    void ITouchPortalEventHandler.OnActionEvent(ActionEvent message)
        => ExecuteEvent(message, _asyncEventHandler.OnActionEvent);

    void ITouchPortalEventHandler.OnBroadcastEvent(BroadcastEvent message)
        => ExecuteEvent(message, _asyncEventHandler.OnBroadcastEvent);

    void ITouchPortalEventHandler.OnClosedEvent(string message)
        => ExecuteEvent(message, _asyncEventHandler.OnClosedEvent);

    void ITouchPortalEventHandler.OnInfoEvent(InfoEvent message)
        => ExecuteEvent(message, _asyncEventHandler.OnInfoEvent);

    void ITouchPortalEventHandler.OnListChangedEvent(ListChangeEvent message)
        => ExecuteEvent(message, _asyncEventHandler.OnListChangedEvent);

    void ITouchPortalEventHandler.OnSettingsEvent(SettingsEvent message)
        => ExecuteEvent(message, _asyncEventHandler.OnSettingsEvent);

    void ITouchPortalEventHandler.OnUnhandledEvent(string jsonMessage)
        => ExecuteEvent(jsonMessage, _asyncEventHandler.OnUnhandledEvent);
}
```