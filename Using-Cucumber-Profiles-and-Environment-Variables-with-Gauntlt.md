### Applicable Use Case(s)
Use environment variables in attack script profiles. This is useful when the target hostname, paths, or other profile element, for a given attack script differs server-to-server or environment-to-environment. 

For example, you want to run the same attack script in your development, test, and production environments. But the target hostname is different. Setting environment variables in the cucumber profile and using environment variables in the attack script allow you to sync identical attack scripts in all environments.

### Steps to leveraging Cucumber Profiles and Environment Variables
#### 1. Confirm a folder called `config` exists in the Gauntlt home directory. 
This folder should appear by default. 
(Note: When you run the gauntlt command, the config folder must be in your current working directory)
#### 2. Editing the `config\cucumber.yml` file
A basic Cucumber profile may consist of a "default profile" (Note: You may specify more environment variables for use in attack profiles and the environments you run these on can have different hostnames)

>

 **Example `cucumber.yml`**

     default: TEST_HOSTNAME=scanme.nmap.org
    

#### 3. Use Environment Variables in the profiles of the attack scripts
You need a section called "And the following environment variables:" in the attack profile of your attack script. The column name for the table must say "environment_variable_name"

>

     And the following environment variables:
     | name      | environment_variable_name |
     | hostname  | TEST_HOSTNAME             |

See `examples/nmap/simple-env-var.attack` for an example adaptation from the original `examples/nmap/simple.attack` attack script

***

### How do you know it worked? 
After running `gauntlt examples/curl/modified-simple.attack`, the very first line of the output should say "Using the default profile..."

**An excerpt:**

    $ gauntlt examples/nmap/simple-env-var.attack
    Using the default profile...
    Feature: simple nmap attack (sanity check)

***
### Troubleshooting
1. I don't see "Using the default profile..." message when I run my attack
Make sure you are:
* Running gauntlt from the same working directory as the `config` folder
* Attack script consists of an attack profile that calls to the environment variable
* Cucumber profile in `config\cucumber.yml` has the same environment variable name as that in the attack profile

***

### More Information
* [Cucumber Profiles](https://github.com/cucumber/cucumber/wiki/cucumber.yml)
* [Cucumber Environment Variables] (https://github.com/cucumber/cucumber/wiki/Environment-Variables)