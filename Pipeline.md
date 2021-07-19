We can choose between some options to use the Pipeline class.

- You can call directly in the constructor using dependency injection. By using this you cannot use a request key when executing the pipeline, if you need this it is better to use the option below `IPipelineInitializer`.
```csharp
public PipelineExample(IPipeline<ContextExample> pipeline)
{
   // ...
} 
```

- Or we have a 'helper' implementation that you can use by just calling the interface `IPipelineInitializer`. 
```csharp
public PipelineExample(IPipelineInitializer<ContextExample> pipelineInitializer)
{
   // ...
} 
```
When using in this way, it is possible to implement a pipeline with a external request key by calling the method `Initializer` and passing the value.
```csharp
// Without request key
PipelineInitializer.Initialize();
// With external request key
PipelineInitializer.Initialize(requestKey);
```