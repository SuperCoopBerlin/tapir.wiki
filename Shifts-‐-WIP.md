Shifts are a nice a good representation of what the state of Tapir is: some parts are old, some parts are new. Some are simple, some are complex. Some are well tested, others... less. 
* First we'll go through the shift attendance process, from a member registering to a shift to it's shift score being updated, highlighting which parts of the code are responsible for what.
* Then we'll see different ways to structure our code and which we try to prioritize in Tapir
* Finally, we'll look at how this gets tested.

# The shift attendance process


WIP 

* Go from a member registering to an ABCD shift or flying shift to the member office updating the attendance (user to views links)
* Explain target structure (small models & views, bigger services) and that it's not applied well everywhere
* Why tests:
  * Tests are documentation, each test case makes a feature explicit
  * Tests make updating foreign code muuuuch safer
* Writing tests:
  * Unit vs Integration
  * Goal: only one test should break
  * Test function name format: test_tested_case_result
  * Factories
  * Mocks
  * Time-independance
  * Testing requests vs testing service methods
  * Tests run automatically on GitHub (we have an OpenSource plan with unlimitted minutes)
  * Commands to run all tests or only an app or only a file
  * Call service methods vs do client calls vs use selenium