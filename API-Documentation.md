#### [linescan.scan()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanscan) ####
**linescan.scan(_filename_, _lineno_, _endLine=None_, _encoding=None_)**

> Scan line _lineno_ from a file named _filename_. Specifing  _endLine_ (both implicitly or explicitly)
will scan from _lineno_ to _endLine_. __encoding__ is any [valid encoding](http://docs.python.org/3/library/codecs.html#standard-encodings).
Defaults to the value of `locale.getpreferredencoding(False)` if parameter is `None`.

#### [linescan.clearscans()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanclearscans) ####
**linescan.clearscans()**

* Default: Run automatically after `10` (ten) stored scans

> Clear all previously stored readings. Run this if the scans are no longer needed or the maximum number is not reached.

#### [linescan.showerrors()](https://github.com/le717/linescan.py/wiki/API-Documentation#linescanshowerrors) ####
**linescan.showerrors(_errorValue_)**

* Default: False

> Option to raise an `Exception` upon any error. Setting _errorValue_ to `True` will raise exceptions,
while setting _errorValue_ to `False` or leaving empty will restore default behavior (`return False`)
