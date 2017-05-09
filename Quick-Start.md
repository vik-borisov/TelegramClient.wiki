### The first step is getting a instance of the ITelegramClient interface:

``` C#
 var client = new ClientFactory.BuildClient(ApiId, ApiHash, ServerAddress, ServerPort);
```

Parameters `ApiId`,` ApiHash`, `ServerAddress`,` ServerPort` you can get on the official [page](https://my.telegram.org/apps) Telegram

### The next step is to set up a connection to the Telegram server

``` C# 
await client.ConnectAsync();
```

### The third step is authentication
Ask Telegram send us a phone authentication code

``` C# 
var hash = await client.SendCodeRequestAsync(NumberToAuthenticate);
```

We write the code from the SMS into the variable `code`

Sending to Telegram authenticate request

``` C# 
var user = await client.MakeAuthAsync(NumberToAuthenticate, hash, code);
```

If user have two factor authentification, then code must be

``` C#
TlUser user;
try
{
    user = await client.MakeAuthAsync(NumberToAuthenticate, hash, code);
}
catch (CloudPasswordNeededException)
{
    var password = await client.GetPasswordSetting();
    var passwordStr = PasswordToAuthenticate;

    user = await client.MakeAuthWithPasswordAsync(password, passwordStr);
}
```

The Telegram client saves the session in the bin folder of your application after successful authentication. The default name is session.dat. Authentication is performed once, the next time a session file is used.

Check passed authentication through method 
``` C# 
var isAuthorized = client.IsUserAuthorized();
```
### To receive updates, you must subscribe to the event
``` C#
client.Updates.RecieveUpdates += update =>
{
    // handle updates
};
```

### To send message you must call the method
``` C#
await client.SendMessageAsync(new TlInputPeerUser { UserId = userId}, messsage);
```