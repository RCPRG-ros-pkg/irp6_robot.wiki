# Setting up the Eclipse environment and project

### Run and configure Eclipse
Download and unpack <a href=https://www.eclipse.org>Eclipse IDE for C/C++ Developers</a>.

To improve the indexer behavior, increase the default memory allocation in eclipse ini file e.g. 

   * [[%ATTACHURL%/eclipse.ini][eclipse.ini]]

Open new console

Source your workspace if you have not done it before.

   * e.g. for irp6: ```source ws_irp6/underlay/devel/setup.bash```


Run Eclipse in the same console.
```
cd ~/<your_eclipse_path>
./eclipse
```

Choose proper eclipse workspace (e.g. for irp6 *ws_irp6*)

Select <b>File->New->Makefile Project from Existing Code</b>.

Select catkin workspace that you want to build in Eclipse (for example <i>underlay</i> folder in your IRPOS workspace *~/ws_irp6/underlay*).

Right-click on your project and select <b>Properties</b>. 

Click <b>C/C++ Build</b>, and uncheck <b>Use default build command</b> box.

Write new <b>Build command</b>:

```
catkin_make -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCATKIN_ENABLE_TESTING=OFF
```

Then go to <b>C/C++ General</b> and select <b>Preprocessor Include Paths, Macros etc.</b>
Select <b>Providers</b> tab, and change following entries:
   * check <b>CDT GCC Built-in Compiler Settings [Shared]</b>
   * check <b>CDT GCC Build Output Parser</b>
      * In <b>CDT GCC Build Output Parser</b> modify <b>Compiler command pattern</b>:

```
(.*gcc)|(.*[gc]\+\+)|(.*clang)
```

Add eigen paths:
   * C/C++ General -> Paths and Symbols -> Includes -> Add */usr/include/eigen3/* Add to all configuration, add to all languages

### Build project

Now you can build your project in Eclipse using <b>Project->Build All</b>.


### Code formatter
Import the code style for your C++ code:
C/C++ General -> Formatter - > Enable project specific -> import -> eclipse-cpp-google-style.xml
   * The file is stored in main repository of the project (e.g. for irp6 *ws_irp6/underlay/src/irp6_robot/eclipse-cpp-google-style.xml*)
   * Please, use the formatter any time you safe the files. 

### Code style and cpplint errors

Install eclipse plug-in from https://marketplace.eclipse.org/content/cppstyle.
   * Check if cpplint.py is installed in your system, and check the path to this file. This script is already installed at our labs.
      * If not download the [[%ATTACHURL%/cpplint.py.txt][file]], change its extension to *.py*, add executable attribute and add its directory to system path.
   * In project settings check CppStyle -> Enable project specific settings -> Run cpplint on save. The cpplint warnings will be shown in the problems tab any time you save the file.
   * Before committing the files it is obligatory to remove all of the cpplint errors. Most of them occur, when you do not use proper code formatter.

### cppcheck errors

Install eclipse plug-in from http://marketplace.eclipse.org/content/cppcheclipse.

   * In project settings check cppcheclipse -> check for all known issues. 
   * Then you can perform checking by calling  cppcheck->Run cppcheck from the project menu. The cppcheck errors and warnings occur in "problems" tab.  You will be prompted to set path to cppcheck first time you call the check. Usually it is */usr/bin/cppcheck*.
   *  Before committing the files all of the errors should be eliminated and warnings should be analyzed. 

### Python code highlighting

   * install eclipse colorer plugin: http://colorer.sf.net/eclipsecolorer/ 

### Jenkins system to check the quality of software
   * https://robotyka.ia.pw.edu.pl/build/


