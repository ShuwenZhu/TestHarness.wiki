Welcome to the TestHarness wiki!

# Requirements:
Your Single-User Test Harness:

1. Shall be prepared using the latest version of Visual Studio, and written in the standard C++ programming language, using the standard C++ libraries.
2. Shall provide a TestHarness class that defines an executor method, accepting any callable object that accepts no arguments and returns a bool predicate to indicate success or failure.
    The executor method Shall invoke a passed callable object in the scope of a try block. If exceptions are thrown, the catch block you define for this method shall log test failure and the contents of the exception message.
3. Shall support linking any number of callable objects for execution, and shall provide a mechanism for executing that sequence.
4. Shall provide a multi-level logging mechanism, intended to show:
        just pass-fail status
        application specific messages for pass and fail, along with the result
        detailed debugging output that includes, on failure, values of application specific variables, and an optional time-date stamp
5. Shall provide a sequence of tests demonstrating all the features of your TestHarness.

# Point by point!

1. Done- Visual studio 2019!
2. So we need a .h file defining the TestHarness class, with a method that accepts a callable object (void). This method returns True/False.
3. Multiple callable objects need to be testable- We can provide a method for doing so, probably through a passed in list of objects or something similar that we iterate over.
4. Logging! We need a logging .cpp/.h, which would allow us to do have multiple levels (debug, info, error) and report the pass/fail status.
5. TestCase repo (created) that we then use to show multiple instances of TestCases running. Tests should be object related (show all the exceptions we catch and the outputs) and harness related (Show logging features, multiple callable objects passed in)