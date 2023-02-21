This detailed desciption will help to build the project from zero to runnable test scenarios. 

# First steps

## Create a VS Code project
The official documentation of how to create a project.
https://learn.microsoft.com/en-us/visualstudio/ide/create-new-project?view=vs-2022

[ℹ️](https://emojipedia.org/information/) It is not necessary to overcomplicate it. Just create an empty project.

## Connect version control
The official documentation: https://code.visualstudio.com/docs/sourcecontrol/github

## Initialization and depencies
1. Initialize the project, the `package.json` file is created
 > ```shell
 > npm init --yes
 > ```
2. Install dependencies, they are added to `package.json`
> ```shell
> npm install playwright chai prettier @cucumber/cucumber cucumber-html-reporter
> ```