The neural2d standalone console program should compile and run anywhere there is an ISO-standard C++-11 compiler. It has been successfully tested in the following environments:

* Fedora 20 using g++ 4.8  
* Ubuntu 14.04 using g++ 4.8  
* Windows 7 using the minGW port of g++

Currently there is a bug preventing the GUI to run (See issue [#1](/davidrmiller/neural2d/issues/1) ). Otherwise the GUI does work on Windows 7 when run with Python 3.x, using PyQt4.

Note that Python-PyQt4 is dependent on Microsoft Visual C++ libraries.
In the absence of Visual C++, you can install the Microsoft Visual C++ 2010
Redistributable Package, found at:

[http://www.microsoft.com/en-in/download/details.aspx?id=5555](http://www.microsoft.com/en-in/download/details.aspx?id=5555)

Currently there are a couple of places in the code conditionally compliled with #ifdef _WIN32. Once the Windows port is working, those OS-dependent things should be collected in a single place.
