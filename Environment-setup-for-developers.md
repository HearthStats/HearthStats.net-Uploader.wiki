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

Note: You need Scala 2.11 for this project, and Eclipse IDE (in stable versions) does not yet support multiple versions of Scala. Here are three ways to get add Scala to Eclipse

### Scala support in Spring Tool Suite

If you're using the [Spring Tool Suite](http://spring.io/tools) version of Eclipse, you can add Scala support from the Extensions list:
* View the Dashboard (Help > Dashboard)
* Click the Extensions tab
* Tick the Scala IDE for Eclipse checkbox
* Click Install

### Full IDE download

If you're using a standard version of Eclipse, then you need to manually download and install Scala support. 

* _Download the IDE for Scala >= 2.11.1_ \\ http://scala-ide.org/download/sdk.html
* Follow the instructions it gives you

### Update sites

_These are not required to add if you download the full IDE above._

Alternately install these plugins:
* Help > Install New Software...
* Click Add... then add each of these sites:
** Scala plugins : http://download.scala-ide.org/sdk/helium/e38/scala211/stable/site
** m2e for scala : http://alchim31.free.fr/m2e-scala/update-site
* Follow the install process to install the plugins

## Import project
Open Eclipse, select `File > Import > Existing Maven Project`

## Start the uploader

To run the application from Eclipse, there is a little trick. You need to run ```net.hearthstats.Main```, from the context of the project related to your OS.

![](http://i.imgur.com/VWsDJQ4.png)

This is because the implementation of ```ProgramHelper``` is platform-specific. (this class allows to detect the process of HearthStone, take screenshots, find the HS logs ...)