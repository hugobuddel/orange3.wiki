# Orange installation instructions for the Kapteyn Astronomical Institute

> #####
> # Intialization
> #

> # Set an installation directory
> export ORANGEDIR=${HOME}/myorange3
> cd $ORANGEDIR

> # Add modules
> module add anaconda3/1.9.2
> module add qt/4.8.5

> # Fix QTDIR
> echo $QTDIR
> #/Software/users/modules/6/software/qt/4.8.5/lib
> export QTDIR=/Software/users/modules/6/software/qt/4.8.5

> # Fix LD_LIBRARY_PATH
> echo $LD_LIBRARY_PATH
> #/Software/users/modules/6/software/qt/4.8.5/lib:/opt/oracle:/usr/local/pgplot
> export LD_LIBRARY_PATH=/Software/users/modules/6/software/anaconda3/1.9.2/lib:${LD_LIBRARY_PATH}


> #####
> # Setup Virtual Environment
> #

> # Create a virtual environment
> curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.11.6.tar.gz
> tar xvf virtualenv-1.11.6.tar.gz
> python virtualenv-1.11.6/virtualenv.py --system-site-packages --distribute orange3env

> # And activate it
> source orange3env/bin/activate
> which python
> #.../orange3env/bin/python

> # Move some files around to allow sip to write into the include directories
> ls -l $ORANGEDIR/orange3env/include
> #lrwxrwxrwx 1 buddel 130 69 May 21 11:58 python3.3m -> /Software/users/modules/6/software/anaconda3/1.9.2/include/python3.3m/
> rm $ORANGEDIR/orange3env/include/python3.3m
> cp -avi /Software/users/modules/6/software/anaconda3/1.9.2/include/python3.3m/ $ORANGEDIR/orange3env/include


> #####
> # SIP
> #

> # Install SIP, the same (4.15.4) already installed for python2
> wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.15.4/sip-4.15.4.tar.gz
> tar -xzvf sip-4.15.4.tar.gz
> cd sip-4.15.4

> python3 configure.py \
>    -e $ORANGEDIR/orange3env/include/python3.3m

> make
> make install
> cd ..

> # Set PYTHONPATH for sip
> export PYTHONPATH=$ORANGEDIR/orange3env/lib/python3.3/site-packages:${PYTHONPATH}

> # Test SIP
> python3 -c "import sip; print(sip.SIP_VERSION_STR)"
> #4.15.4


> #####
> # PyQT
> #

> wget http://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.10.3/PyQt-x11-gpl-4.10.3.tar.gz
> tar -xvf PyQt-x11-gpl-4.10.3.tar.gz

> pushd PyQt-x11-gpl-4.10.3

> # use configure.py instead of configure-ng.py
> python3 configure.py --confirm-license
> make
> make install

> popd

> # Test
> python -c "from PyQt4.QtGui import QGraphicsDropShadowEffect"
> # shouldn't do anything
>  

> #####
> # Simple Orange dependencies
> #

> # Should all be there already
> pip install numpy
> pip install scipy
> pip install scikit-learn
> pip install nose
> pip install mock
> pip install Jinja2
> pip install Sphinx


> # These are not really optional at all
> pip install psycopg2
> pip install pyqtgraph


> #####
> # Bottlechest
> #

> git clone https://github.com/biolab/bottlechest.git

> pushd bottlechest

> make pyx cfiles
> python setup.py install

> popd


> #####
> # qt-graph-helpers
> #

> git clone https://github.com/biolab/qt-graph-helpers.git

> pushd qt-graph-helpers

> python3 setup.py build
> python3 setup.py install

> popd


> #####
> # Orange
> #

> #git clone https://github.com/biolab/orange3.git
> #git clone https://github.com/hugobuddel/orange3.git
> git clone git@github.com:hugobuddel/orange3.git

> pushd orange3

> python3 setup.py develop

> popd


> #####
> # Test Orange
> #

> python3 -m Orange.canvas


> #####
> # Run Orange from scratch
> #

> module add anaconda3/1.9.2
> module add qt/4.8.5

> #export ORANGEDIR=${HOME}/myorange3

> export QTDIR=/Software/users/modules/6/software/qt/4.8.5
> export LD_LIBRARY_PATH=/Software/users/modules/6/software/anaconda3/1.9.2/lib:${LD_LIBRARY_PATH}
> export PYTHONPATH=$ORANGEDIR/orange3env/lib/python3.3/site-packages:${PYTHONPATH}

> source $ORANGEDIR/orange3env/bin/activate

> python3 -m Orange.canvas

