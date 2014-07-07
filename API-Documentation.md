The API has been intentionally kept simple, making linescan.py easy to use. Example usage of these functions can be found in the [`examples`](https://github.com/le717/linescan.py/tree/master/examples) directory.

#### class [linescan.LineScan()](https://github.com/le717/linescan.py/wiki/API-Documentation#class-linescanlinescan) ####

[Link.](#linescancleanscans)


#### [LineScan.scan()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanscan) ####
* Parameters: `filename, lineno, endline=None, encoding=None`

> Scan line _lineno_ from a file named _filename_. Specifying  _endline_ will scan _filename_ from _lineno_ to _endline_. If _endline_ is the string "end", however, the file will be scanned starting at _lineno_ to the end of the file. _encoding_ is any [valid encoding](http://docs.python.org/3/library/codecs.html#standard-encodings).
Defaults to the value of `locale.getpreferredencoding(False)` if parameter is `None` or not given.

> **New in v1.1.0: _endLine_ parameter changed to _endline_**  

#### [LineScan.rescan()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanrescan) ####
* Parameters: `filename=None`

> Update previous scan of _filename_ with changes from disk. If _filename_ is ommited, all stored files will be rescanned. If _filename_ has not been previously scanned, `False` will be returned unless `Exception` raising has been enabled.

> **New in v1.1.0**

#### [LineScan.cleanscans()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescancleanscans) ####
* Parameters: `cleanscan=False`

> If _cleanscan_ is set to `True`, new line characters will be removed from both ends of a line or block of text. New line characters are preserved by default.

> **New in v1.2.0**

#### [LineScan.clearscans()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanclearscans) ####
* Parameters: N/A

> Clear all previously stored readings. Run this if the scans are no longer needed or the maximum number of stored scans (`10`) will not be reached.

#### [LineScan.showerrors()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanshowerrors) ####
* Parameters: `errorvalue=False`

> Option to raise an `Exception` upon any error. Setting _errorvalue_ to `True` will raise exceptions,
while setting _errorvalue_ to `False` or leaving empty will restore default behavior (`return False`)

> **New in v1.1.0: _errorValue_ parameter changed to _errorvalue_**

#### [LineScan.debug()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescandebug) ####
* Parameters:  `scannum=False, storednum=False, autoclear=True`

> If _scannum_ is set to `True`, the current number of stored scans will be returned as in integer. For a continually updated value, run inside a loop. _storednum_ is an integer value stating how many scans should be stored. This allows the default number of stored scans (namely, `10`) to be changed. Setting _storednum_ to `False` or omitting the parameter will reset the value. Setting _autoclear_ to `False` will disable automatic clearing of stored scans once the limit is reached. In effect, this will override any scan limit imposed. Omitting the parameter or restoring the default value will reactivate the automatic clearing. **Note: upon resetting the _autoclear_ parameter, all previous scans will be immediately cleared.**

> **New in v1.1.0: _autoclear_ parameter**
