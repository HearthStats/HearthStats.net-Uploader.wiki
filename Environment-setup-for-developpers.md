# Setup
Clone the repository to your computer (git clone ...). It takes several minutes since all jar dependencies are stored in the repository.

[Download ant](https://ant.apache.org/bindownload.cgi) if you want to build outside an IDE

# Build (command line)
For windows : 
`ant build_windows`

For Macintosh :
`ant build_osx`

# IDE Setup
Open Eclipse, select `File > New > Project`

Select _Java Project from Existing Ant Build File_

Select the `build.xml` file and the javac task matching with your system (Windows / OSX)