- [Article](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0)

## Generated (Our Standard id [Refit](https://github.com/reactiveui/refit))

```cs
using Refit;

namespace Weknow.Backend.WebTest.APIs;

public interface ITodoSvc
{
    [Get("/todos")]
    Task<Todo[]> GetTodosAsync();

    [Get("/todos/{id}")]
    Task<Todo> GetTodoByIdAsync(int id);
}
```

Register

```cs
services.AddRefitClient<ITodoSvc>()
        .AddWeknowPolicyHandler()
        .ConfigureHttpClient(c => c.BaseAddress = TODO_END_POINT);
```



### More
- [Generated Client](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0#generated-clients)
  - [Refit](https://github.com/reactiveui/refit)
  - [Apizr](https://www.apizr.net/)