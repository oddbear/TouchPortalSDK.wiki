If the log contains to much noise from the SDK, add the `TouchPortalSDK` section with `Warning` or `Error` level.
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "TouchPortalSDK" : "Warning" 
    }
  }
}
```