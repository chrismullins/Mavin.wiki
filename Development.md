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

# Installing Dependencies on Mac OS X and Linux
First, I recommend setting up a virtualenv so that none of these versions conflict with packages you already have installed, or want to install in the future. [Instructions here.](https://wiki.archlinux.org/index.php/Python/Virtualenv)

Next, you need to install Qt4.  [Installers and source code for qt 4.8.6 can be found here.](https://download.qt.io/archive/qt/4.8/4.8.6/) Install or build qt4.8.6, and make note of the location of **qmake**.

Next we need to build and install SIP and PyQt4.  [Instructions for that are here](http://movingthelamppost.com/blog/html/2013/07/12/installing_pyqt____because_it_s_too_good_for_pip_or_easy_install_.html) but I've written a short script to do this as well.  Replace the `/path/to/qmake` with your actual path to qmake.

```
wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.17/sip-4.17.tar.gz
wget http://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.4/PyQt-x11-gpl-4.11.4.tar.gz
tar xzf sip-4.17.tar.gz && cd sip-4.17
python configure.py
make
sudo make install
cd ..
tar xzf PyQt-x11-gpl-4.11.4.tar.gz  && cd PyQt-x11-gpl-4.11.4
python configure.py -q /path/to/qmake
make
sudo make install
```

If you can run `python` and type `import PyQt4` into the interactive shell, that should be good.

Next, install the rest of the requirements by pasting the following into a file named `requirements.txt`:
```
numpy==1.9.2
neo==0.3.3
scipy==0.16.1
pyqtgraph==0.9.10
```
Run `$ pip install -r requirements.txt` and this should install everything else you need.