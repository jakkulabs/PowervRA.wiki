We currently use PSake to automate some of our build process.

```build.ps1``` is a wrapper for the processes defined in ```build.psake.ps1```. It depends on the following modules:

* Psake
* Pester
* PSScriptAnalyzer
* PlatyPS

Each task in ```build.psake.ps1``` relies on settings provided in ```build.settings.ps1```. By default the build task will be executed but it is possible to select individual tasks. See the Task parameter for more information.

* Build (default)
* Release
* Analyze
* UpdateModuleManifest
* UpdateDocumentation
* BumpVersion
* Test

The default task, build, will execute the following tasks: Analyze, UpdateModuleManifest, UpdateDocumentation

## Examples:

```
.\build.ps1

.\build.ps1 -Task Release

.\build.ps1 -Task Analyze

.\build.ps1 -Task UpdateModuleManifest

.\build.ps1 -Task UpdateDocumentation

.\build.ps1 -Task BumpVersion

.\build.ps1 -Task Test

```

***Note:*** This process is under continuous development and is subject to change at any time.