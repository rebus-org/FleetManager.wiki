Fleet Manager has an external HTTP API, which you may use to write your own integrations.

The API publishes metadata about itself in [Swagger](https://swagger.io/) form, and it auto-generates a web page with documentation about which operations are available.

You can view the Swagger docs by visiting the `/swagger` URL beneath Fleet Manager's root URL – here are some links for the cloud-hosted Fleet Manager:

* Auto-generated docs: https://manager.rebus.fm/swagger
* swagger.json: https://manager.rebus.fm/swagger/v1/swagger.json

To get started using the API, you'll need an access token, which may be generated in "Team Setup" on the "External API" tab. The token must be passed to the API in the `Authorization` HTTP header field with the `Bearer` prefix – in C#, you would do it like this:

```csharp
using var client = new HttpClient
{
    BaseAddress = new Uri("https://manager.rebus.fm"),
    DefaultRequestHeaders = { Authorization = new AuthenticationHeaderValue("Bearer", accessToken) }
};

var json = await client.GetStringAsync($"ui/external/failed-messages/counts?accountId={HttpUtility.UrlEncode(accountId)}");

var response = JObject.Parse(json);

```
assuming that `accessToken` and `accountId` are variables with appropriate values.