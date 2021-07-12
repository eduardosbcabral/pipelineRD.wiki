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