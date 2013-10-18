Gauntlt includes a collection of pre-defined steps that can handle output from the previous step.  We can check stderr and stdout, simple matching, regex matching and even parse XML. Gauntlt gets most of this functionality from [Aruba](https://github.com/cucumber/aruba).  

## Finding the available steps
One of the best ways to get started parsing output is to look through all the steps available to you.  Using the gauntlt CLI you can list out all the available steps. Make sure you are in your working directory with at least one attack file. 
```
$ gauntlt --allsteps
```
Gauntlt has a lot of different ways to parse output.  Here are some examples of steps you can add to your attack files.  For more on working with the Gauntlt command line, please see [Working with the Gauntlt Command Line Interface (CLI)](https://github.com/gauntlt/gauntlt/wiki/Working-with-the-Gauntlt-Command-Line-Interface-(CLI)).


## Examples
In these examples we will be using the Gherkin `Then` but you could easily use `Given` or `When` however we find when paring output you will probably want to use the word `Then` to make it more readable.

### Find a String

```
Then the output should contain "XYZ"
```
```
Then the output should contain:
  """
  Some longer string that you want to find
  And something else you want to match
  """
```
Both of these statements are equal and it is generally better practice to use the triple quote when looking to match for multi-line strings. 

This step will check the entire output from the previous step and see if the output contains this string.  It is sensitive to spacing and sometimes security tools change up the way they present output in standard out so you want to make sure to watch for that.  Nmap output changes and it makes it difficult to use for this type of output parsing.

You can also do negative checks
```
Then the output should not contain "XYZ"
```
```
Then the output should not contain:
  """
  Some longer string that you want to find
  And something else you want to match
  """
```

### Match RegEx

```
Then the output should match /80.tcp\s+open/
```
This uses RegEx to match the output.  In this example it fixes the spacing inconsistencies you sometimes get in output from nmap.  One trick to this method is that you can't use the `/` character (which is why we replace that with a `.` in this example.  

If you want to match the `/` then you need to use the triple quote method as shown below.
```
Then the output should match:
  """
  80\/tcp\s+open
  """
```
Again, you can also do negative checks as well.
```
Then the output should not match /80.tcp\s+open/
```
```
Then the output should not match:
  """
  80\/tcp\s+open
  """
```
