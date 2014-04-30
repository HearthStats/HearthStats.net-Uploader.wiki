# Setup
Clone the repository to your computer. You can either:
* use git to clone the repository, or
* download the source for a release from https://github.com/HearthStats/HearthStats.net-Uploader/releases

It takes several minutes since all jar dependencies are stored in the repository.

A build script for Ant is provided that will make Windows and OS X executables for you without you needing further configuration. [Download Ant](https://ant.apache.org/bindownload.cgi) to do that from your command line, or use Ant directly in your IDE (most Java IDEs like Eclipse, IntelliJ and Netbeans have Ant in-built). 

# Build (command line)
For windows : 
`ant build_windows`

For Macintosh :
`ant build_osx`

# Eclipse IDE Setup
Open Eclipse, select `File > New > Project`

Select _Java Project from Existing Ant Build File_

Select the `build.xml` file and the javac task matching with your system (Windows / OSX)