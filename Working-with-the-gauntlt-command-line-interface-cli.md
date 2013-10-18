Gauntlt's main job is running attacks through the attack files you give it, but it still includes a CLI to help you list attacks, check the version, specify output formatting and more.

## Get help, check version
Let's start with accessing Gauntlt's help information and listing the version. 
```
$ gauntlt --help
$ gauntlt --version
```
## List attacks
To list out all the tools gauntlt has built-in hooks to, just run the following:
```
$ gauntlt --list
```
Gauntlt doesn't install any of these tools (you have to install them and add them to your path) but this is how you can find the most up-to-date list of tools Gauntlt can integrate with.  You will notice in the list there is the `generic` tool which lets you run anything on the command line that you would like.

## Listing steps
Gauntlt has two options to list steps.  They are `--steps` and `--allsteps` and as you might guess they list the steps you can put inside of attack files. What is the difference between the two?  The `--steps` option lists out the steps you use when working with different security and rugged testing tools.  The `--allsteps` lists everything that `--steps` lists but adds in all the aruba steps we include with gauntlt.  These steps are particularly helpful for matching and parsing output.  Find out more about this at: [Output parsing with Gauntlt](https://github.com/gauntlt/gauntlt/wiki/Output-parsing-with-Gauntlt)

```
$ gauntlt --allsteps

File and output parsing steps (using Aruba)
/The default aruba timeout is (\d+) seconds/
/^I append to "([^"]*)" with "([^"]*)"$/
/^I append to "([^"]*)" with:$/
/^I cd to "([^"]*)"$/
/^I overwrite "([^"]*)" with:$/
/^I remove the file "([^"]*)"$/
/^I run "(.*)"$/
/^I run "([^"]*)" interactively$/
/^I run `([^`]*)` interactively$/
/^I run `([^`]*)`$/
/^I successfully run "(.*)"$/
/^I successfully run `(.*?)`(?: for up to (\d+) seconds)?$/
/^I type "([^"]*)"$/
/^I wait for (?:output|stdout) to contain "([^"]*)"$/
/^I write to "([^"]*)" with:$/
/^I'm using a clean gemset "([^"]*)"$/
/^a (\d+) byte file named "([^"]*)" should exist$/
/^a (\d+) byte file named "([^"]*)"$/
/^a directory named "([^"]*)" should exist$/
/^a directory named "([^"]*)" should not exist$/
/^a directory named "([^"]*)"$/
/^a file named "([^"]*)" should exist$/
/^a file named "([^"]*)" should not exist$/
/^a file named "([^"]*)" with:$/
/^an empty file named "([^"]*)"$/
/^it should (pass|fail) with exactly:$/
/^it should (pass|fail) with regexp?:$/
/^it should (pass|fail) with:$/
/^the (stderr|stdout) should not contain anything$/
/^the exit status should be (\d+)$/
/^the exit status should not be (\d+)$/
/^the file "([^"]*)" should contain "([^"]*)"$/
/^the file "([^"]*)" should contain exactly:$/
/^the file "([^"]*)" should contain:$/
/^the file "([^"]*)" should match \/([^\/]*)\/$/
/^the file "([^"]*)" should not contain "([^"]*)"$/
/^the file "([^"]*)" should not exist$/
/^the file "([^"]*)" should not match \/([^\/]*)\/$/
/^the following directories should exist:$/
/^the following directories should not exist:$/
/^the following files should exist:$/
/^the following files should not exist:$/
/^the output from "([^"]*)" should contain "([^"]*)"$/
/^the output from "([^"]*)" should not contain "([^"]*)"$/
/^the output should contain "([^"]*)"$/
/^the output should contain:$/
/^the output should match \/([^\/]*)\/$/
/^the output should match:$/
/^the output should not contain "([^"]*)"$/
/^the output should not contain:$/
/^the output should not match \/([^\/]*)\/$/
/^the output should not match:$/
/^the output(?: from "(.*?)")? should contain exactly "(.*?)"$/
/^the output(?: from "(.*?)")? should contain exactly:$/
/^the stderr from "([^"]*)" should not contain "([^"]*)"$/
/^the stderr should not contain "([^"]*)"$/
/^the stderr should not contain:$/
/^the stderr(?: from "(.*?)")? should contain( exactly)? "(.*?)"$/
/^the stderr(?: from "(.*?)")? should contain( exactly)?:$/
/^the stdout from "([^"]*)" should not contain "([^"]*)"$/
/^the stdout should not contain "([^"]*)"$/
/^the stdout should not contain:$/
/^the stdout(?: from "(.*?)")? should contain( exactly)? "(.*?)"$/
/^the stdout(?: from "(.*?)")? should contain( exactly)?:$/

Gauntlt Attack Steps
/^"(\w+)" is installed in my path$/
/^"arachni" is installed$/
/^"curl" is installed$/
/^"dirb" is installed$/
/^"garmr" is installed$/
/^"nmap" is installed$/
/^"sqlmap" is installed$/
/^"sslyze" is installed$/
/^I launch (?:a|an) "arachni" attack with:$/
/^I launch (?:a|an) "arachni-(.*?)" attack$/
/^I launch (?:a|an) "curl" attack with:$/
/^I launch (?:a|an) "dirb" attack with:$/
/^I launch (?:a|an) "garmr" attack with:$/
/^I launch (?:a|an) "generic" attack with:$/
/^I launch (?:a|an) "nmap" attack with:$/
/^I launch (?:a|an) "nmap-(.*?)" attack$/
/^I launch (?:a|an) "sqlmap" attack with:$/
/^I launch (?:a|an) "sslyze" attack with:$/
/^the "(.*?)" command line binary is installed$/
/^the DIRB_WORDLISTS environment variable is set$/
/^the file "(.*?)" should contain XML:$/
/^the file "(.*?)" should not contain XML:$/
/^the following cookies should be received:$/
/^the following environment variables:$/
/^the following profile:$/
```