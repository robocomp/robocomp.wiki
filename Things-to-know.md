### Issues when mixing Qt4 and Qt5
This is the error you find when RoboComp has been compiled with Qt4 and you start a component compiled with Qt5:
realloc(): invalid pointer
Abortado

### AprilTagsComp links to opencv2
Please change to opencv2 in CMakeListsSpecific.txt if in 18.04

### Adding CPU dependent parameters options for the compiler
If you can check the support of the specific characteristic with in /proc/cpuinfo you can use something similar to this code in the src/CMakeListsSpecific.txt file:
```
if(COMMAND "cat /proc/cpuinfo | grep avx")
  ADD_DEFINITIONS( -mavx2 )
else()
  message("NO AVX")
endif()
```
