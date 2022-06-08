# Selectively rerunning tests

When __vvtest__ is run for the first time in a directory, a subdirectory is created whose name starts with "TestResults." and then is followed by the platform name, then followed by __-o__ option values.  This is the directory tree where all the test executions take place.  Also in the test execution directory, is a cache file and files that contain the list of tests and the results of running the tests.

When __vvtest__ is run again, it recognizes the existing test execution directory and loads the information it contains.  That is, it "remembers" the previous command and the state of each of the test executions.  This allows you, for example, to get the results of a previous test run by executing __vvtest -i__.

## Using __-R__ to rerun tests

By default, a subsequent __vvtest__ run will only run tests that have not been run or that did not finish.  You can cause all tests to be rerun by adding the __-R__ option to the command line.  For example, consider if the test file "mytest.vvt" existed in the current directory and resulted in a single test.
```
s968057% ls
mytest.vvt
s968057% vvtest
<snip>
==================================================
mytest               Exit    pass     1s   07/10 08:18:42 TestResults.Darwin/mytest
==================================================
Summary: 1 pass, 0 timeout, 0 diff, 0 fail, 0 notrun, 0 notdone

Finish date: Sun Jul 10 08:18:43 2016 (elapsed time 1s)
Test directory: TestResults.Darwin
s968057%
s968057% vvtest

--------- no tests to run -----------

s968057%
s968057% vvtest -R
<snip>
==================================================
mytest               Exit    pass     1s   07/10 08:19:02 TestResults.Darwin/mytest
==================================================
Summary: 1 pass, 0 timeout, 0 diff, 0 fail, 0 notrun, 0 notdone

Finish date: Sun Jul 10 08:19:03 2016 (elapsed time 1s)
Test directory: TestResults.Darwin
```
Note how the second execution has "no tests to run", but adding the __-R__ option causes the test to run again.

## Using __-k__ with results keywords

There are a handful of implicit keywords, called "results keywords", that every test knows about.  They are
* __pass__: the test was run and exited cleanly (a zero exit status)
* __diff__: the test was run and exited with a diff exit status
* __fail__: the test was run and exited with a non-zero exit status
* __timeout__: the test was run and was killed due to running out of time
* __notrun__: the test was not launched
* __notdone__: the test was launched but did not finish

These keywords can be used in __-k__ option arguments.  For example, to run all tests again that failed or timed out, do this
```
$ vvtest -k fail/timeout
```
To rerun tests that did not pass or diff, do this
```
$ vvtest -K pass -K diff
```
And to run all tests that did not finish or did not run, do this
```
$ vvtest -k notdone/notrun
```
Note that this last command has the same effect as running without the __-R__ option.  In fact, the __-R__ option does nothing more than _prevent_ the addition of __-k notdone/notrun__ on the command line.  Similarly, if any __-k__ or __-K__ option expression contains a results keyword, then __-k notdone/notrun__ is not added to the command line.

Finally, note that results keyword specifications can be combined with non-results keyword specifications.  For example, this would run all tests that diffed and that had the "mhd" keyword
```
$ vvtest -k diff -k mhd
```

## Rerunning tests selected by parameter or platform

The __-R__ option to rerun tests can be combined with the __-p__ and __-P__ options in order to select tests to rerun by their parameter names and values.  For example, this would rerun all tests that had the "np" parameter name defined and whose value is less than 8:
```
$ vvtest -R -p 'np<8'
```
Similarly, the platform filtering options __-x__ and __-X__ can be used with __-R__ to rerun tests selected by platform.

See the chapter "Filtering and selecting tests" for more information on the filtering/selection mechanisms.


## Using the wipe option to rerun tests

The __-w__ option means _remove all files_ in the test results directory before running.  The behavior then is as if no tests had run previously.


## Rerunning tests by directory

Tests are run based on the current working directory as well.  You can change directory to be somewhere inside the test results tree, then rerun __vvtest__.  The tests that are considered for running are only those in the current working directory or below.  For example,
```
s968057% ls -R
subdir_1 subdir_2
./subdir_1:
test1.vvt
./subdir_2:
test2.vvt

s968057% vvtest
Running these tests:
<snip>
==================================================
test1                Exit    pass     1s   08/06 06:41:17 TestResults.Darwin/subdir_1/test1
test2                Exit    pass     1s   08/06 06:41:17 TestResults.Darwin/subdir_2/test2
==================================================
Summary: 2 pass, 0 timeout, 0 diff, 0 fail, 0 notrun, 0 notdone

Finish date: Sat Aug  6 06:41:18 2016 (elapsed time 1s)
Test directory: TestResults.Darwin

s968057% cd TestResults.Darwin/subdir_2
s968057% vvtest

--------- no tests to run -----------

s968057% vvtest -R
Running these tests:
<snip>
==================================================
test2                Exit    pass     1s   08/06 06:42:29 test2
==================================================
Summary: 1 pass, 0 timeout, 0 diff, 0 fail, 0 notrun, 0 notdone

Finish date: Sat Aug  6 06:42:30 2016 (elapsed time 1s)
```
Note that only "test2" ran when in the __subdir_2__ subdirectory.

Lastly, filtering command line options can be applied when in a subdirectory as well, such as __-p__ and __-k__.
