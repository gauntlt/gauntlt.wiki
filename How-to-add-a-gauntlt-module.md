First, what is a gauntlt module?

A gauntlet module is a test that gauntlt can use and is composed of a set of step definitions, examples, and any necessary files.

### Steps to build a gauntlt module
1. Fork gauntlt
2. Add your code to ./lib/gauntlt/cucumber
3. Code should include examples MODULE_NAME.feature and step definitions in ./lib/gauntlt/cucumber/step_definitions/MODULE_NAME_steps.rb
4. Once you are happy with your module, send us a a pull request and we will add it to the repo.