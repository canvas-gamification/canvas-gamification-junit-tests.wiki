# Test Classes
The tests you write will need to be contained within a test class. Using our framework will require you to extend one of our built-in test classes. Currently, that means extending either `BaseTest` or `BaseRandomTest`.

## BaseTest
This is used for all tests.

What it tests:
1. That the output of the program matches the structure defined by the "Test Sentence".

## BaseRandomTest
This is used when your test contains random clauses (i.e. `RandomInteger`).
> Note: `BaseRandomTest` extends `BaseTest` so all functionality from `BaseTest` remains even if you use `BaseRandomTest`.

What it tests:
1. Everything that `BaseTest` does.
2. That random values in the output behave randomly within their boundaries (i.e. Check that a `RandomInteger(1, 10)` is actually random and not just hardcoded).
3. That random values in the output are always within their set ranges (i.e. Check that a `RandomInteger(1, 10)` is within the range `[1-10)`).

