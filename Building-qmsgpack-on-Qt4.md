The wiki on how to install and build qmsgpack on system:
http://qmsgpack.readthedocs.io/en/latest/install.html

However, building and installing on Linux when both Qt4 and Qt5 are on the system will make qmsgpack configure itself to Qt5. In order to build for Qt4 on Linux, CMakeLists.txt in the project repository has to be modified to look for Qt4 instead of Qt5. This is mainly for the purpose of building for AVI Listener which needs qmsgpack to be built with Qt4.

First, clone repository:

`$ git clone https://github.com/romixlab/qmsgpack.git`

Now go to the repository's root folder and open CMakeLists.txt:

```sh
cd msgpack
sudo vim CMakeLists.txt
```
Scroll down and find the line which contains (It should be line 22):

```cmake
option (QT4_BUILD "BUild with Qt4")
```
...and add the following code in the line right below it (line 23):

```cmake
set(QT4_BUILD ON)
```

A few lines down, you'll find an if statement (line 29 after modification):

```cmake
if (Qt5Core_FOUND)
```

Change this line to...

```cmake
if (Qt5Core_FOUND AND NOT QT4_BUILD)
```

The following changes will make qmsgpack to prioritise building with Qt4. Finally, exit the text editor and make a build folder and commence with cmake.

```sh
mkdir build && cd build
cmake ..
make
sudo make install
```
NB: The output of the cmake command should say something about not being able to find Qt5 and building with Qt4 instead.
