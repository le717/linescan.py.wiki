The API has been intentionally kept simple, making linescan.py easy to use. Example usage of these functions can be found in the [`examples`](https://github.com/le717/linescan.py/tree/master/examples) directory.

#### [linescan.scan()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanscan) ####
* Parameters: `filename, lineno, endLine=None, encoding=None`

> Scan line _lineno_ from a file named _filename_. Specifying  _endLine_ will scan _filename_ from _lineno_ to _endLine_. _encoding_ is any [valid encoding](http://docs.python.org/3/library/codecs.html#standard-encodings).
Defaults to the value of `locale.getpreferredencoding(False)` if parameter is `None` or not given.

#### [linescan.clearscans()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanclearscans) ####
* Parameters: N/A

> Clear all previously stored readings. Run this if the scans are no longer needed or the maximum number of stored scans (`10`) will not be reached.

#### [linescan.showerrors()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanshowerrors) ####
* Parameters: `errorValue=False`

> Option to raise an `Exception` upon any error. Setting _errorValue_ to `True` will raise exceptions,
while setting _errorValue_ to `False` or leaving empty will restore default behavior (`return False`)

#### [linescan.debug()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescandebug) ####
* Parameters:  `scannum=False, storednum=False`

> If _scannum_ is set to `True`, the current number of stored scans will be returned as in integer. For a continually updated value, run inside a loop. _storednum_ is an integer value stating how many scans should be stored. This allows the default number of stored scans (namely, `10`) to be changed. Setting _storednum_ to `False` to omitting parameter will reset the value.
