Here we'll have a look at some existing tests and try to explain them, hoping to make it easier to get started writing tests for people who are not used to it. 

We'll start with tests relative to the `FrozenStatusService`. They are in `tapir.shifts.tests.test_FrozenStatusService.TestFrozenStatusService`. Since this file may change after this page is written, here are the links to the [service file](https://github.com/SuperCoopBerlin/tapir/blob/8ca93ac694df0f288d8f27fa6e0e9848be9081a9/tapir/shifts/services/frozen_status_service.py) and to the [test file](https://github.com/SuperCoopBerlin/tapir/blob/8ca93ac694df0f288d8f27fa6e0e9848be9081a9/tapir/shifts/tests/test_FrozenStatusService.py) as they are at the time of writing. Concrete examples will be copied from that version.

Let's go through the test file from top to bottom and stop at interesting lines.

# Base class

```python
class TestFrozenStatusService(TapirFactoryTestBase):
```
Most of our test classes inherit from `tapir.utils.tests_utils.TapirFactoryTestBase`, which itself inherits from `django.test.testcases.TestCase`.
`TapirFactoryTestBase` adds a few helper function to login with as a Vorstand or Member office user. It also sets the randomization seed for all Factories, so that tests generate the exact same test objects on every run.

# Mocking time
```python
    NOW = datetime.datetime(year=2020, month=1, day=30, hour=16, minute=37)

    def setUp(self) -> None:
        mock_timezone_now(self, self.NOW)
```
`setUp()` is run automatically before each test. Since the `FrozenStatusService` depends on the current time, we "mock" the current time using `mock_timezone_now`. See [time-independance](https://github.com/SuperCoopBerlin/tapir/wiki/Shifts-%E2%80%90-Automated-tests#time-independance). That means that we replace the time function that Django would otherwise use by a temporary one that always returns the same value. This makes our tests more stable. 

# First simple test
```python
def test_shouldFreezeMember_memberAlreadyFrozen_returnsFalse(self):
        shift_user_data = ShiftUserData()
        shift_user_data.attendance_mode = ShiftAttendanceMode.FROZEN
        self.assertFalse(FrozenStatusService.should_freeze_member(shift_user_data))
```
We start by looking at `FrozenStatusService.should_freeze_member`, that tells us if a member should, well, get frozen. If a member is already frozen, they should not get re-frozen: that would create a log entry, send them an email...

## Test method name
The function name follows our [naming convention](https://github.com/SuperCoopBerlin/tapir/wiki/Shifts-%E2%80%90-Automated-tests#naming-convention): 
* `test` every test function starts with "test
* `shouldFreezeMember` then comes the name of the element that we are testing. Here we put the method name, the name of the service is already specified in the test file name and the test class name.
* `memberAlreadyFrozen` this is the "case" that we are testing, that is the context in which we are testing
* `returnsFalse` this is the expected result.

## Test content
This test follows the usual pattern of "given, when, then":
* Given a ShiftUserData that is already frozen, this is the "state of the world" that the test runs in
* When we call the `should_freeze_member` function, this is the action that we perform
* Then the result should be False, this is the expected result

The "given" part is usually done by mocking functions and calling factories: we create the objects that let us define the starting situation.

The "when" part is usually a function call or a client request (there is no client request in this test file, we'll look at a separate one after).

The "then" part is usually a sequence of `self.assert...`. Since we inherit from `TestCase` we have access to a many variants of `self.assert`. Using the appropriate one produces more readable messages when the test fails. 