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

### Changing the camera of the OsgViewer
Find the place where the code osgviewer is created (probably specificworker.cpp).
You will probably find some code similar to this:
```
	osgGA::TrackballManipulator *tb = new osgGA::TrackballManipulator;
	// The place where the camera will have its home position
	osg::Vec3d eye(osg::Vec3(-1100,900., 0000.));
	// The point where the camera will look at
	osg::Vec3d center(osg::Vec3(0.,400.,-0.));
	// Define where the camera have it up/top position
	osg::Vec3d up(osg::Vec3(0.,1.,0.));
	// Set the Home / Default /Intial position of the camera. It's also the position where it goes when you use the spacebar
	tb->setHomePosition(eye, center, up, false);
	osgView->setCameraManipulator(tb);
```
Take a look to the fourth parameter of the setHomePosition. It must be false to set a manual home position.

### Linking problem for old components with newest Robocomp framework
Recently the cmake files of Robocomp have been modified to add compatibility of ice with c++11 and older versions of c++.
If you have your own components and want to run these with the current Robocomp framework, but your are getting linking errors like *undefined reference to* and references to ICE libraries methods or definitions, you probably have to check and edit src/CMakeList.txt adding to the TARGET_LINK_LIBRARIES the ${Ice_LIBRARIES} variable, so the resulting line would look something like:
```
TARGET_LINK_LIBRARIES( AprilTagsComp ${QT_LIBRARIES} ${LIBS} ${STATIC_LIBS} ${SPECIFIC_LIBS} ${Ice_LIBRARIES})
```
After editing this file try to run
```
make clean
rm CMakeCache.txt 
cmake .
make
```

### Limit in Ice buffers default size to transmit large packets
If you experiment problems with moving large data chunks among components, include the directive bellow with an appropiate size in the etc/config file of both, the sending and receiving components. If you are using publish/subscribe through STORM, include this line also in /opt/robocomp/etc/rcnode.conf and restart STORM by killiing the rcnode script and restarting it.

Ice.MessageSizeMax=2000000