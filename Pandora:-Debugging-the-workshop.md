## I'm getting a compiler error when trying to install PandoraPFA, something about TinyXML

TinyXML is 3rd party code that Pandora uses to parse XML files. It's possible for the workshop (since it's from back in 2016), that tiny XML give you warnings. We have the default compiler settings to turn all warning into errors (and this stops the build). To avoid this, you need to add the following option to your cmake command for PandoraPFA:
```bash
-DCMAKE_CXX_FLAGS="-Wno-implicit-fallthrough -std=c++11"
```

The `no-implicit-fallthrough` stops the tiny XML warnings becoming errors, and the `c++11` option is required because otherwise we overwrite some of the CXX flags and the version will default to `c++98`!