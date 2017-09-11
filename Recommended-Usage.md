## Create and Initialize RestClient
Register the client in your program with Dependency Injection.
```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<IRestClient>(new RestClient(new Uri("https://server.uri/")));
}
```

> ### Note
> RestClient is intended to be instantiated once and re-used for each api server separately throughout the life of an application. Especially in server applications, creating a new RestClient instance for every request will exhaust the number of sockets available under heavy loads. This will result in SocketException errors.

## Create API service class 
Create a class to contain your API proxy implementation.

```cs
public class ServerApi {
    peivate readonly IRestClient _client;

    public ServerApi(IRestClient client) {
        _client = client;
    }

    public IRestRequest<User> GetUser(int id)
        => _client.Get<Offer>($"api/users/{id}");

    public IRestRequest CreateUser(UserContract contract)
        => _client.Put($"api/users", contract);
}
```

## Register the service
```cs
services.AddScoped<ServerApi>();
```
## Inject and use!
```cs 
    UserContract contract = new UserContract { Name = "John Smit" };
    User user = await _serverApi.CreateUser(contract)
        .BadRequest((string errorMessage) => Console.WriteLine(errorMessage))
        .SuccessAsync(() => Console.WriteLine("success"));
```
Or native usage:
```cs
    IRestRequest<User> request = await _serverApi.GetUser(id)
    request.Handler.RegisterCallback(HttpStatusCode.Forbidden, throw new Exception());
    User user = await request.ExecuteAsync()
```
> ### Note
> RestClient will throw **UnhandledResponseException** if you didn't handle http status code returned by the server. You can handle this case by any global exception filter and show global message to the user.
