# The __vvtest__ test harness

__vvtest__ is a test harness designed for running verification, validation and regression type tests on workstations and on batched, cluster machines.  Being a stand-alone product, it can also be used by analysts to help manage sets of simulations.

The inline documentation is obtained with __vvtest --help__ and can be used as a reference.  The current document is structured by topic.


### Getting started

* [Obtaining and installing __vvtest__](Obtaining-and-installing-vvtest)
* [Writing and running a simple test](Write-and-run-a-simple-test-script)
* [Specifying the files used by a test](Test-source-files)
* [Scanning for test files](Scanning-for-test-files)
* [Rerunning tests](Rerunning-tests)
* [Writing test files](Writing-test-files)


### Header directives (#VVT: specifications)

* [General format and common attributes](Header-directive-format)
* [link and copy](Link-and-copy-source-files): Soft link or copy working files into the test execution directory
* [testname](The-testname-directive): Set the name of the test or define multiple test names in the same file
* [enable](Enabling-and-disabling-tests): Enable or disable a test based on platforms and options
* [skipif](Skipping-tests): Skip tests based on evaluation of a python expression
* [keywords](Test-keywords): Arbitrary keyword strings and implicit keywords
* [parameterize](The-parameterize-directive): Create multiple test instances with different parameter names and values
* [analyze](The-analyze-directive): Define an analysis test for a parameterized test
* [sources](Marking-additional-test-files): Associate additional source files with a test
* [timeout](The-timeout-directive): Set a specific runtime limit for a test
* [baseline](baselining): Define a baseline or re-baseline operation
* [include](Inserting-directives-from-another-file): Read and insert files containing more directives
* [depends on](General-test-dependencies): Specify test-to-test dependencies
* [preload](Preload-label): Define a label to pass to the preload user plugin function


### Parameterizing tests

* [Parameterizing a test](Parameterizing-a-test)
* [Writing an execute/analyze test](Writing-an-execute-analyze-test)
* the importance of the "np" parameter, and "ndevices" parameter
* Using the "analyze only" option and writing tests that work with it
* [Using staging in parameterized tests](Using-staging-in-parameterized-tests)
* [Setting parameterized values on the command line](Set-parameterized-values-on-command-line) with the -S option


### Runtime behaviors

* [Filtering and selecting tests](filtering)
* [Selectively rerunning tests](rerunning)
* [Using arbitrary option strings](options)
* [Using the script utilities](Script-Utilities)
* [Marking tests for Test Driven Development](markingTDD)
* [Specifying test timeouts](testtimes)
* [Encoding Test Results in Return Code](Encoding-Test-Results-in-Return-Code)
* [Testing with devices](Testing-with-devices), such as GPUs
* [Saving and Using Test Runtimes](Saving-and-Using-Test-Runtimes), for runtime filtering and batch performance
* the special "long" keyword
* Directory locking and the __--force__ option


### Configuration

* [Configuration overview](Configuration-overview)
* [Platform configuration](Platform-configuration)
* [Project specific configuration and plugins](Project-specific-configuration-and-plugins)
* [Project provided script utilities](projectscripts)
* Setting a termination function in the project script_util_plugin.py file


### More

* [General test dependencies](General-test-dependencies)
* [Integration with Jenkins using JUnit](Integration-with-Jenkins-using-JUnit)
* [Integration with Kitware CDash](Integration-with-Kitware-CDash)
* [Writing test results to JSON files](Writing-test-results-to-JSON-files)
* [Test baseline mechanism](baselining)
* [Inserting header directives from another file](Inserting-directives-from-another-file)
* batch mode
* tracking and using test run times
* The __-s__ or __--search__ option
* [Automating ssh with keytab.py](Automating-ssh-with-keytab.py)
* The old [inline documentation](Old-inline-documentation)