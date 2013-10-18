## Get started using gauntlt in 3 easy steps
To get started with gauntlt we recommend ruby 1.9.3.  

## 1. Install the gem
```
$ gem install gauntlt
```

## 2. Create a simple attack

Here is a very simple network attack using the nmap adapter.  Before you get started with this, make sure you have installed nmap and it is in your `PATH`

Create a file called `nmap-simple.attack` and add this to it, replacing example.com with the host you want to attack.
```
Feature: simple nmap attack to check for open ports

  Background:
    Given "nmap" is installed
    And the following profile:
      | name     | value       |
      | hostname | example.com |

  Scenario: Check standard web ports
    When I launch an "nmap" attack with:
      """
      nmap -F <hostname>
      """
    Then the output should match /80.tcp\s+open/
    Then the output should not match:
      """
      25\/tcp\s+open
      """
```

## Run gauntlt
Run gauntlt to launch the attack defined above.  By default gauntlt will search the directory it is in and all sub-directories for files ending with the `.attack` extension. 
```
$ gauntlt
```
You can also be sure to just run a single attack:
```
$ gauntlt ./nmap-simple.attack
```

Thats it! For more attack examples, refer to the [examples directory](https://github.com/gauntlt/gauntlt/tree/master/examples) in the main repo.