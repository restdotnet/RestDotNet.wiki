### Basic Usage

If you only have a small number of one-off requests to make to an API, you can use RestDotNet like so:

```c#
using RestDotNet;

await new RestClient(new Uri("http://server/"))
    .Put<User>("api/users", new UserContract())
    .BadRequest((string error) => Console.WriteLine(error))
    .SuccessAsync(user => Console.WriteLine(user.Id));
```
> RestClient is intended to be instantiated once and re-used for each api server separately throughout the life of an application. Especially in server applications, creating a new RestClient instance for every request will exhaust the number of sockets available under heavy loads. This will result in SocketException errors. See [Recommended Usage for an example](https://github.com/restdotnet/RestDotNet/wiki/Recommended-Usage).

### Note about error handling
RestClient will throw **UnhandledResponseException** if you didn't handle http status code returned by the server. You can handle this case by any global exception filter and show global message to the user.