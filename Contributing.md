## How to contribute

* Fork the repository
* Clone to your work space ```git clone https://github.com/[username]/PowervRA.git```
* Check out the development branch ```git checkout development```
* Create a new feature branch from development ```git checkout -b feature-my-new-feature```
* Work on your new feature
* Analyze & create tests
* Create a pull request

## Guidelines

New functions:
* Should contain clear help, including examples
* Should not generate any PSScriptAnalyzer errors 
* Should be accompanied by a Pester test
* Should use other Get/Set/New/Remove functions as templates

Pull requests:
* Should contain a clear description of the new functionality 
* Should include the names of any new functions
* Should include a the names of any functions that have been modified (if applicable)

## Build tasks

When working on your branch you can use the following build tasks to make life easier:

* ```.\build.ps1 -Task Analyze``` to analyze the module with PSScriptAnalyzer. This will tell you if any code does not meet our standards.

* ```.\build.ps1 -Task UpdateModuleManifest``` will update the module manifest with any new functions that have been added in the feature branch. If you make changes to the module manifest, **please do not commit them** as this could cause conflicts when we come to merge the pull request.
