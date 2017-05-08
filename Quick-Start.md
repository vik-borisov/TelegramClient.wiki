### The first step is getting a instance of the ITelegramClient interface:

`var client = new ClientFactory.BuildClient(ApiId, ApiHash, ServerAddress, ServerPort);`

Parameters `ApiId`,` ApiHash`, `ServerAddress`,` ServerPort` you can get on the official [page](https://my.telegram.org/apps) Telegram

### The next step is to set up a connection to the Telegram server

`await client.ConnectAsync();`
