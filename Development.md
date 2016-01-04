**You should set up the development environment if**:
 * you're running Linux, Mac OS X, or 32-bit Windows as these platforms do not yet have packages (coming soon), or
 * you would like to modify the code of MAVIN for any reason.

MAVIN is written in Python2, and the recommended version is [Python v2.7.11, available here](https://www.python.org/downloads/).

Once Python 2 is correctly installed, the next step is installing the required dependencies.

# Installing Dependencies on Windows

This is easy since the necessary wheel archives have already been built.  First, install NumPy v1.9.2 linked to the Intel Math Kernel Library (MKL) by downloading one of these [NumPy 1.9.2 + MKL wheel archives](https://drive.google.com/folderview?id=0B5cy8Xwy7iU9bU5FdkZNbVFyZjg&usp=sharing).
Install it with 

`$ pip install <file>`

(I had to host these myself because Gohlke took down his 1.9.2 since the next version has been released.  Sorry for the inconvenience.)

Next, simply download the following files from [Chris Gohlke's Windows Binaries for Python](http://www.lfd.uci.edu/~gohlke/pythonlibs/):
* [PyQt4](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyqt4): `PyQt4-4.11.4-cp27-none-win32.whl` or `PyQt4-4.11.4-cp27-none-win_64.whl`
* `pyqtgraph-0.9.10-py2.py3-none-any.whl`

The run 
`$ pip install <file>` for each of those as well.

Finally, a 
`$ pip install neo` 
should be all that's left.