# Why tests
Automated tests are a great, we should write more of them. There's probably more reasons than listed below, but here are the few that came to my mind.

## They are comprehensive
While we develop a feature, we usually test it manually while developping, for example by clicking through our new view or calling our function from a Django shell. However, when a feature gets bigger, manually testing everything can get quite long. It becomes very tempting to skip a part because we're sure it works or to forget test it. 

Similarly, changes that we think affect only one part of the code may affect other, unexpected parts. If those other parts are tested, we are safer.

## They enable us to work with foreign parts of the code
If we have to update a part of the code that we didn't know, we are often scared to do it. Even if the code we change is well written, it is difficult to be confident that our changes are covering all the same bases as the original version did. Automated tests can give us that confidence and give us the courage to update, refactor, improve...

## They are a great documentation
Even if code is written clearly, it can be hard to deduce from the code itself what the intended changes are. By written test functions, we can give those test function names that make explicit what the code implies. For example, `TestFrozenStatusService.test_shouldFreezeMember_memberIsNotExpectedToDoShifts_returnsFalse` tells us that members that are exempted from shifts should not be frozen. Reading the names of the functions that touch our target code, we can get an understanding of what that code does.

# The different kinds of tests
unit vs integration
client vs function vs selenium

# Running tests
usual commands

# Github workflows

# Factories

# Mocks

# Good practices
only one test should break
naming test functions
time-independance