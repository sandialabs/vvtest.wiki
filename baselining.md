# Baselining and re-baselining tests

Many tests have a file or files that are used as the "correct" answer.  Too large a deviation from this baseline file is considered a "diff".  Many times the application will change and while not wrong, will cause a difference in the results.

This happens frequent enough that __vvtest__ has a mechanism to facilitate re-baselining.

## Simple baseline file copy

Consider the following "rebase.py.vvt" file:
```python
#!/usr/bin/env python
#VVT: link : baseline.txt
#VVT: baseline : output.txt, baseline.txt

import script_util as util

fp = open( 'output.txt', 'w' )
fp.write( 'Answer = 1.2\n' )
fp.close()

util.unixdiff( 'output.txt', 'baseline.txt' )
util.if_diff_exit_diff()
```
This test produces an "answer" in the form of a file called "output.txt".  It then compares this output to a baseline file, "baseline.txt".

Suppose the answer changes to "1.3" and the baseline file needs to be updated.  This can be accomplished by running the test (which should diff), then running `vvtest -b`.  For example:
```
s968057% grep Answer rebase.py.vvt
fp.write( 'Answer = 1.3\n' )
s968057% vvtest -R
Running these tests:
...
==================================================
rebase.py            Exit    diff     1s   02/09 11:47:27 TestResults.iDarwin/rebase.py
==================================================
Summary: 0 pass, 0 timeout, 1 diff, 0 fail, 0 notrun, 0 notdone

s968057% vvtest -b
Baselining these tests:
==================================================
rebase.py            Exit    diff     1s   02/09 11:47:27 TestResults.iDarwin/rebase.py
==================================================
Summary: 0 pass, 0 timeout, 1 diff, 0 fail, 0 notrun, 0 notdone
baselining rebase.py...done
```
This copied the "output.txt" file to the test source directory over the top of "baseline.txt".  If the test is run again, it should pass:
```
s968057% vvtest -R
Running these tests:
==================================================
rebase.py            Exit    diff     1s   02/09 11:47:27 TestResults.iDarwin/rebase.py
==================================================
...
==================================================
rebase.py            Exit    pass     1s   02/09 11:47:38 TestResults.iDarwin/rebase.py
==================================================
Summary: 1 pass, 0 timeout, 0 diff, 0 fail, 0 notrun, 0 notdone
```

## Rebaseline syntax

There are a few ways to do rebaselining.  The first is to use basic file copy:
```python
#VVT: baseline (attributes) : testfile, baseline [testfile2, baseline2 [...] ]
```
Note that standard attributes can be used here.  For example,
```python
#VVT: baseline (parameters="np=1") : testfile.txt, baseline.txt
```
Expressions can be used, such as
```python
#VVT: baseline (parameters="np=1 or np=2") : testfile.txt, baseline.txt
```
Multiple files can be rebaselined such as
```python
#VVT: baseline : testfile1.txt,baseline1.txt testfile2.txt,baseline2.txt
```
Or in line continuation form:
```python
#VVT: baseline : testfile1.txt, baseline1.txt
#VVT::           testfile2.txt, baseline2.txt
```

A different way to do rebaselining is with a script.  A script can be called that will be executed when __vvtest -b__ is run, which will manually perform the file copying.  The syntax is
```python
#VVT: baseline (file) : some_script.py
```

The test script itself ("rebase.py.vvt" in the first example on this page) can be used to do the rebaselining as well.  Specify the command argument to be sent into the test script:
```python
#VVT: baseline (argument) : --baseline
```
The option name specified here is arbitrary.