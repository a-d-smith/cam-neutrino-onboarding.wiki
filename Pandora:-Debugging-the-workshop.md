## I'm getting a compiler error when trying to install PandoraPFA, something about TinyXML

TinyXML is 3rd party code that Pandora uses to parse XML files. It's possible for the workshop (since it's from back in 2016), that tiny XML give you warnings. We have the default compiler settings to turn all warning into errors (and this stops the build). To avoid this, you need to add the following option to your cmake command for PandoraPFA:
```bash
-DCMAKE_CXX_FLAGS="-Wno-implicit-fallthrough -std=c++11"
```

The `no-implicit-fallthrough` stops the tiny XML warnings becoming errors, and the `c++11` option is required because otherwise we overwrite some of the CXX flags and the version will default to `c++98`!

## When I try to compile the workshop content, cmake it fails saying we have the wrong version of PandoraSDK

It's possible that there is some kind of version mismatch, where the WorkshopContent version is too modern for the PandoraPFA version you checked out (v02-08-03). Try checking out `v01-00-00` of WorkshopContent, cleaning the build directory, running cmake again, and then compiling.
```bash
cd $MY_TEST_AREA/WorkshopContent
rm -rf build
git checkout v01-00-00  # If you have made changes this might complain - maybe git stash them?
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH="$ROOT_CMAKE_MODULE_PATH;$MY_TEST_AREA/PandoraPFA/cmakemodules" \	
  -DPandoraSDK_DIR=$MY_TEST_AREA/PandoraPFA \	
  -DPANDORA_MONITORING=ON \
  -DPandoraMonitoring_DIR=$MY_TEST_AREA/PandoraPFA \
  -DLArContent_DIR=$MY_TEST_AREA/PandoraPFA ..
make -j4 install
```