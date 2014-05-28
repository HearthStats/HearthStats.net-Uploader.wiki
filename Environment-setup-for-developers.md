# Setup
Clone the repository to your computer. You can either:
* use git to clone the repository, or
* download the source for a release from https://github.com/HearthStats/HearthStats.net-Uploader/releases

It takes several minutes since all jar dependencies were stored in the repository.

Now the build is managed with maven so it is pretty standard.

# Build (command line)
`mvn package -DskipTests` (we still have to fix those)


# Eclipse IDE Setup

## Scala setup

### Full IDE download
http://scala-ide.org/download/sdk.html

### Update sites

Scala plugins : http://download.scala-ide.org/sdk/helium/e38/scala211/stable/site

m2e for scala : http://alchim31.free.fr/m2e-scala/update-site

## Import project
Open Eclipse, select `File > Import > Existing Maven Project`
