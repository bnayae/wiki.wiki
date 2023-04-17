# Client

## WeKnow GraphQL client

```cs
public class XXX : IXXX
{
    private readonly ILogger _logger;
    private readonly IGraphQLClient _clientQl;

    private const string QUERY = @"
      query xxx($var1: String!) {
        xxx(var1: $var1, lang: $lang) {
          ...xxxInfo
          children {
            ...xxxInfo
          }
        }
      }
      
      fragment xxxInfo on XxxType {
        key
        title
      }";	

    public XXX(
        ILogger<XXX> logger,
        IKeyed<IGraphQLClient> qlFactory )
    {
        _logger = logger;
        _clientQl = qlFactory ["xxx"];
    }

    async ValueTask IXXX.ExportAsync(string parm)
    {
        var (data, errors) = await _clientQl.QueryGqlxxx(QUERY,  new { var1 = parm });
        if (data == null) throw new ArgumentNullException("empty xxx result");
        foreach (var x in data)
        {
            // ...
        }
    }
}
```

Registration (TODO: wrap it with a single method extension)

```cs
services.AddWeknowHttpClient("xxx",
                            c => c.BaseAddress = new Uri("https://xxx.prod-aws.weknow.network/"));
services.AddGraphQLClient("xxx");
```

Entity & Code Generation

```cs
[GenGqlQueryExec("xxx")]
public record IndustryHierarchicEntry 
{
}
```

## [Chillicream](https://chillicream.com/docs/strawberryshake/get-started/console)

- install tools
```bash
dotnet new tool-manifest
dotnet tool install StrawberryShake.Tools --local
```

- NuGet   
```bash
StrawberryShake.Transport.Http
StrawberryShake.CodeGeneration.CSharp.Analyzers
# Microsoft.Extensions.DependencyInjection
# Microsoft.Extensions.Http
```

- Generate Client  
```bash
dotnet graphql init {{ServerUrl}}/graphql/ -n {{ClientName}}
# optional for multi-project solution
dotnet graphql init {{ServerUrl}}/graphql/ -n {{ClientName}} -p {{RelativePathToProjectFolder}}
```

- Customization: change `.graphqlrc.json`
```json
{
  "schema": "schema.graphql",
  "documents": "**/*.graphql",
  "extensions": {
    "strawberryShake": {
      "name": "{{NAME}}",
      "namespace": "{{NAMESPACE}}",
      "url": "{{URL}}",
      "dependencyInjection": true
    }
  }
}
```
- Create new query document: for example GetWhatever.graphql with the following content:
```graphql
query GetWhatever{
  sessions(order: { title: ASC }) {
    nodes {
      title
    }
  }
}
```

- `dotnet build`  
  and see the results under the `Generated` folder

- Register it
```cs
var serviceCollection = new ServiceCollection();
serviceCollection
       .AddConferenceClient()
       .ConfigureHttpClient(client => client.BaseAddress = new Uri("https://{{DOMAIN}}/graphql"));
IServiceProvider services = serviceCollection.BuildServiceProvider();
IConferenceClient client = services.GetRequiredService<I{{NAME}}Client>();

var result = await client.GetWhatever.ExecuteAsync();
result.EnsureNoErrors();
foreach (var item in result.Data.Sessions.Nodes)
{
    Console.WriteLine(item.Title);
}
```

# Best Practices

- [Apollo GraphQL](https://www.apollographql.com/docs/react/data/operation-best-practices/)
