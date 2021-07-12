**PipelineRD** is a library that implements the chain of responsability pattern and brings to you many features to make your code more resilient, readable and easier to maintain. Supports `net5.0`.

This library is an improved version of the [PipelineR](https://github.com/gambarra/PipelineR), refactored and better to use it.

## Setup

Install the package via NuGet first:
`Install-Package PipelineRD`

PipelineRD has some dependencies such as:
- Polly: used to implement the retry policy to the steps.
- DiagramBuilder: custom library made by us to help the building of the visual documentation using [Mermaid-JS](https://github.com/mermaid-js/mermaid), a markdown diagramming and chart tool.
- Fluent Validation: to add a validator to the pipeline and use it to implement the fail fast principle.
- Serilog: to log a possible pipeline error.

You will need to configure the pipeline using the extension method `IServiceCollection.UsePipelineRD` and it's child methods, allow you to register the type of cache that you will use, the dependency injection of all pipeline services and the documentation that will be generated after each run.

#### Initial configuration
```csharp 
public void ConfigureServices(IServiceCollection services) 
{
  services.AddMvc();

  services.UsePipelineRD(x => 
  {
      // ...
  });
}
```

#### Inner cache configuration
You can use two types of cache, in memory and redis. Both cache settings contains a `TTLInMinutes` property that will hold the value to how many minutes the cache will get hold in place and a `KeyPreffix` that will be used to preffix the cache data key. The redis settings contains a connection string property that will be used to connect.
```csharp 
services.UsePipelineRD(x => 
{
    x.UseCacheInMemory(new MemoryCacheSettings());
    // Or
    x.UseCacheInRedis(new RedisCacheSettings());
});
```