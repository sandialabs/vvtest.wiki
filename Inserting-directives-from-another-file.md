In a header directive section, the directives from a second file can be inserted into the current file.  For example, consider a file called `incl.txt` with contents
```
#VVT: link : somefile.txt
#VVT: copy : otherfile.dat
```
Then the directives in this file:
```
#VVT: parameterize : np=1 4
#VVT: include : incl.txt
```
would be processed as a file with these header contents
```
#VVT: parameterize : np=1 4
#VVT: link : somefile.txt
#VVT: copy : otherfile.dat
```
Relative file path names are relative to the file using the __include__ specification.

The __include__ keyword has an alias - the keyword __insert directive file__ can also be used.

The file includes can be controlled using certain attributes: __testname__, __platform__, and __option__. For example,
```
#VVT: include (testname=foo) : somefile.txt
#VVT: include (platform="not Linux") : otherfile.txt
#VVT: include (option="dbg") : dbgfile.txt
```
And more than one attribute can be specified in the same directive (separate with commas).