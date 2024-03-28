# Generating Code Coverage Reports

## Why?
Code coverage is an useful metric to assure ourselves that we are properly testing our code where we need to.

## How

### Installation
#### Coverlet
Firstly, take a look at [this repository](https://github.com/coverlet-coverage/coverlet).  We'll be using this to analyze our code coverage.

Install it by using this command: `dotnet tool install --global coverlet.console`.

#### ReportGenerator
We'll also be installing `reportgenerator` to generate useful HTML pages to look at our code coverage.

Install that like so: `dotnet tool install --global dotnet-reportgenerator-globaltool`.

### Usage
Since our tests are in three separate assemblies, I believe we have to run coverlet three separate times.

Here is an example of how we would check code coverage on the `IntegrationTests` assembly.


`coverlet IntegrationTests/bin/Debug/net8.0/IntegrationTests.dll --target "dotnet" --targetargs "test IntegrationTests --no-build" --format opencover --output "integration"`


And if we run all three, this is the resulting reportgenerator command:

`reportgenerator "-reports:functional.opencover.xml;integration.opencover.xml;unit.opencover.xml" "-targetdir:coveragereport" -reporttypes:Html`


## Additional Information
I believe I'm going to try to automate this and add it to the CI in the future.
