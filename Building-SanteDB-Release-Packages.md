# Building SanteDB Packaged Releases

Recently the SanteDB team added the `build-all.bat` file. This file can be used to build a complete copy of the SanteDB products:

* SanteDB Core APIs
* SanteDB iCDR Server
* SanteDB dCDR SDK
* SanteDB dCDR WWW Host
* SanteDB Applets

This is useful when you wish to package a complete SanteDB distribution of products. 

## Getting the Build Environment Ready

The tool will verify your build environment prior to every execution of a build. To ease your setup you should install the following toolchain:

* Microsoft Visual Studio 2019 (Community, Professional or Enterprise)
* Inno Setup Compiler 6.x 
* 7-zip
* Dotnet Core Build Environment

Next, you will need to clone this GIT project: 

```
git clone https://github.com/santedb/santedb
cd santedb
```

Finally you will need to create a `third-party` directory in your cloned project. In this you will place:

* A compiled version of `SQLCipher.dll` [see: SanteDB SQLCipher-Almagamated](https://github.com/santedb/SqlCipher-Amalgamated)
  * Note: SQLCipher can be compiled and used as open source , binaries of it are not distributed.
  * Note: You can place a vanilla `sqlite3.dll` file in this directory named `sqlcipher.dll` (encryption will not work)
* The Microsoft .NET Framework 4.7x redistributable as `netfx.exe`
* The Microsoft Visual C++ 2010 redistributable as `vc2010.exe`
* The Microsoft Visual C++ 2015-2019 universal redistributable as `vcredist_x86.exe`

## Building with `build-all.bat`

You can run the build-all command with the following options:

`build-all.bat version branch [nosign] [notag] [pubnuget] [nodocker] [debug]`

Where:

* `nosign` - Indicates you do not want to add digital signatures to the output (use this if you're just building a debug version)
* `notag` - Does not create a new tag in GIT for the version
* `pubnuget` - Publish the packages to nuget
* `nodocker` - Don't package docker containers
* `debug` - Use the `/p:Configuration=Debug` option rather than `/p:Configuration=Release` when compiling