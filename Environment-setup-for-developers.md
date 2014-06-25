# Setup
Clone the repository to your computer. You can either:
* use git to clone the repository, or
* download the source for a release from https://github.com/HearthStats/HearthStats.net-Uploader/releases

It takes several minutes since all jar dependencies were stored in the repository.

Now the build is managed with maven so it is pretty standard.

# Build (command line)
`mvn package` 


# Eclipse IDE Setup

## Scala setup

Note : You need scala 2.11 for this project, and Eclipse IDE (in stable versions) does not yet support multiple versions of scala.

### Full IDE download
_Download the IDE for Scala >= 2.11.1_

http://scala-ide.org/download/sdk.html

### Update sites
_These are not required to add if you download the full IDE above._

Scala plugins : http://download.scala-ide.org/sdk/helium/e38/scala211/stable/site

m2e for scala : http://alchim31.free.fr/m2e-scala/update-site

## Import project
Open Eclipse, select `File > Import > Existing Maven Project`

## Start the uploader

To run the application from Eclipse, there is a little trick. You need to run ```net.hearthstats.Main```, from the context of the project related to your OS.

![](http://i.imgur.com/VWsDJQ4.png)

This is because the implementation of ```ProgramHelper``` is platform-specific. (this class allows to detect the process of HearthStone, take screenshots, find the HS logs ...)