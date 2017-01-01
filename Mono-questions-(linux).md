stCoCserver & stGeoUpdate is 32bit binary, Mono 3.0.0 or higher compatible

##MONO required:
* libcurl
* libsqlite
* [libgdiplus](https://github.com/mono/libgdiplus/archive/master.tar.gz) the master branch from Github, or [mono-project](http://download.mono-project.com/sources/libgdiplus/)

### Alias configuration libgdiplus
Edit /etc/mono/config and add next line in configuration section:

````
<dllmap dll="gdiplus" target="/path/to/lib/libgdiplus.so" />
<dllmap dll="gdiplus.dll" target="/path/to/lib/libgdiplus.so" />
````

### Alias configuration libsqlite
Edit /etc/mono/config and add next line in configuration section:

````
<dllmap dll="sqlite3" target="/usr/lib/libsqlite3.so" os="!windows,osx" cpu="x86"/>
<dllmap dll="sqlite3" target="/usr/lib/libsqlite3.so" os="!windows,osx" cpu="x86-64"/>
<dllmap dll="sqlite3" target="/usr/lib/libsqlite3.0.dylib" os="osx"/>
````