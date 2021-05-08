## Listener thread
The reason why the application does not close after `Main` is "done" when running the plugin, is because events are picked up by a listener thread.<br />
This is a foreground thread that will hold the application open, as long as the SDK is connected to TouchPortal.<br />
The listener thread will then become the "new main" thread.

This is also the most common way of doing this.

```csharp
_listenerThread = new Thread(ListenerThread) { IsBackground = false };
_listenerThread.Start();

private void ListenerThread()
{
    while (true)
    {
        try
        {
            var message = _streamReader.ReadLine()
                  ?? throw new IOException("Socket closed.");

            //React on the message/event here:
            Console.WriteLine(message);
        }
        catch (IOException exception)
        {
            //Do some close logic.
            return;
        }
        catch (Exception exception)
        {
            //Ignore, log, etc.
        }
    }
}
```

## Close / Exceptions

The listener thread can be closes in this scenarios:
- Socket closed (message returned is null), ex. TouchPortal Exits.
- IOException is thrown.
- Close message is sent. ex. Plugin was stopped from Settings.
- Plugin closes. ex. Developer Calls the Close method.

When the listener thread is closed, it would normally take down the whole process, since no more foreground threads is running.<br />
However, to be sure, it could be a good idea to call `Environment.Exit(0);` from your plugin `OnClosedEvent` Method. <br />
This way the plugin will exit, even if there are other foreground threads running.

## Why not async/await?
Async/await is a good approach in two scenarios _responsiveness_ and _scalability_.<br />
None of these fit well for the kind of task of this SDK, so for now we don't se any reason to use the async implementation.<br />

It would also introduce a lot of drawbacks like:
- A listener thread must still be created, and then we a lot more threads in the process.
- Adds complexity to the design.
- More edge-cases can occur, think: Mono, dotnet, FullFramework, linux, mac, windows etc.
- Harder for non-experienced developers.

Therefor we use `ReadLine` and not `ReadLineAsync` in this SDK.

However, you are free to use async await for parallelization of your actions.<br />
Or if you use another approach, please tell us about it. :)