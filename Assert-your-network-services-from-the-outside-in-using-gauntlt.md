### Background
Gauntlt is a harness for outside-in tests that can check for network services using nmap.  Using nmap we can assert which ports we expect to be open and which ones we expect to be closed. We can also assert that only certain ports should be open and that all others should be closed.  Both examples below have their advantages and depending on what you want to do you might even want to create two different `.attack` files.

### How to Assert Specific Open and Closed ports
Create an attack file `my.attack` in your local directory and add this to it.
```
@slow
Feature: Assert specific ports are open and closed
Scenario: Assert production ports are open and our dev and test ports are closed
  When I launch an "nmap" attack with:
    """
    nmap -F <hostname>
    """
  Then the output should match /80.tcp\s+open/
  And the output should match /443.tcp\s+open/
  And the output should not match /25.tcp\s+open/
  And the output should not match /8080.tcp\s+open/
```
To run this, just run `$ gauntlt` wherever you put the `my.attack` file.

This is great, but it doesn't let the user check that a new port, like `22` didn't show up as open in the list.  You could start writing a bunch of `And the output should not match` assertions but it would probably be better to skip this and use the below method.

### How to Assert a service list and port list
This is dependent on the output of your version of nmap.  Before you try this example, it would be best to run nmap `nmap -F google.com` and make sure your output matches the below.  Once you feel good with your output being what you want it to be, create a new attack `my_ports.attack` and add this to it.
```
@slow
Feature: Assert only the expected ports are open

  Scenario: Verify server is open on expected ports only and no new ports become available
    Given "nmap" is installed
    And the following profile:
      | name | value      |
      | host | google.com |
    When I launch an "nmap" attack with:
      """
      nmap -F <host>
      """
    Then the output should match:
      """
      PORT\s+STATE\s+SERVICE
      80/tcp\s+open\s+http
      443/tcp\s+open\s+https

      Nmap done
      """
```
To run this, just run `$ gauntlt` wherever you put the `my_ports.attack` file.

This may flap a bit between your environments if you have different services available.  