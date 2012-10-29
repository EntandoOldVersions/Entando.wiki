# Entando in production: how to prepare a server, how to deploy your Entando based application

## Intro
This guide is aimed at a well defined environment:

* Ubuntu 12.04 LTS - Server - @32bit
* Fresh install, no additions but openssh-server
* Application based on Entando 3.0.0

BTW, we'll be very glad to review any proposed addition for different environments (and bug fixes for this environment, of course)!

### Conventions
* `myportal` will be the name of our fictional Entando based application
* `www.mydomain.com` will be the [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name) (minus the trailing dot) where our fictional Entando based application will be deployed at

## Part 1: how to prepare a server
### The quick way: only for the brave guy who knows it all
I jotted down a couple of bash scripts which you can use to set up a server in 10 minutes.

__If you can't read them and understand every single command, then this is not the way you were meant to follow.__

Just skip the rest and go straight to the normal-paced way.

So, for the quick way:  
* SERVER: the ip or hostname of the **remote** machine that you want to prepare for Entando
* LOCAL: your own machine, from which you will launch the scripts pointing to SERVER

1. have a machine with a fresh install of Ubuntu 12.04 LTS Server; this is SERVER
1. install openssh-server on SERVER
1. on SERVER, give `root` a password so you can now log in as root
1. (optional) on SERVER, have also a regular user which is also a sudoer (more on this later)
1. download somewhere on LOCAL: https://gist.github.com/raw/3973728/e2daa1c135dec6814f1277bc743fcc1baafd9596/provision-entando-1-system-update.sh
1. download somewhere on LOCAL: https://gist.github.com/raw/3973728/ff97d7fd99e636da1fc20f271b8097131d490cdc/provision-entando-2-system-environment.sh
1. open and edit `provision-entando-2-system-environment.sh`, find this block at the very top:  
```bash
# BEGIN conf
# Edit as needed
HOST_PUBLIC_IP="123.123.123.123"
FQDN="www.mydomain.com"
APPNAME="helloentando"
PG_USER="uentando"
PG_PASSWORD="pentando"
ENTANDO_VERSION="3.0.0"
#
# END conf
```
and set the appropriate values, knowing that:  
  * `HOST_PUBLIC_IP` is the public ip address of SERVER
  * `FQDN` is the FQDN you pointed to SERVER using whatever tool your domain registrar gave you
  * `APPNAME` is the name of the Entando based application you want to deploy on this server
  * `PG_USER` is the username of the user you want to create and use for your application
  * `PG_PASSWORD` is the password you want that user to have
  * `ENTANDO_VERSION` is the version of Entando you want the script to use when it creates a placeholder application for you to check the various configurations when it's done (ok, you should leave this untouched)
1. on LOCAL: `cat provision-entando-1-system-update.sh | ssh root@SERVER /bin/bash`
1. if you didn't have a regular user on SERVER which is also a sudoer, create it now just like the ending of the previous script suggested you to do (in other words: having it is no more optional at this point)
1. on LOCAL: `cat provision-entando-2-system-environment.sh | ssh root@SERVER /bin/bash`
1. wait a minute after the final reboot, then point your browser to `FQDN` and rejoyce

### The normal-paced way
(work in progress)

## Part 2: how to deploy your Entando based application
This is the official recommended way to deploy an Entando based application in production.

You may find it to be slightly to very different from your own best practices, and your are free to proceed as you wish.

Nonetheless, this way has been tested throughly in a number of deploys and proved itself to be well suited and sometimes also the smartest way to deploy an Entando based application.

### Gettin Ready
Put the sources of `myportal` in a proper place, like `~/Work/Deploy`, resulting in something like:
```
$> pwd
/home/trumbitta/Work/Deploy/myportal
$> ls
buildProperties.xml  buildTasks.xml  build.xml  pom.xml  src
```

Now edit a few simple configuration files.  
The values in the following examples must of course be adapted to your environment:
#### 1. `buildProperties.xml`  
```xml
[... ignorable snippet ...]
        <property name="postgres.hostname" value="localhost" />
        <property name="postgres.port" value="5432" />
        <property name="postgres.username" value="myuser" />
        <property name="postgres.password" value="mypassword" />
[... ignorable snippet ...]
       <property name="tomcat.home.path" value="/var/lib/tomcat6" />
[... ignorable snippet ...]
```
#### 2. `src/main/filters/filter-production.properties`  
```properties
# [... ignorable snippet ...]
profile.application.baseurl.hostname=www.mydomain.com
profile.application.baseurl.port=
profile.application.baseurl.port.separator=
# [... ignorable snippet ...]
profile.tomcat.home=/var/lib/tomcat6
# [... ignorable snippet ...]
```

#### 3. (Bonus) `src/main/config/systemParams.properties`
If you need it (ok, this is actually pretty much inevitable), you can make Entando use [ImageMagick](http://www.imagemagick.org/) for its image processing routines.
```properties
# [... ignorable snippet ...]

#
# set this parameter to true if imagemagick is installed on the system and you need to use it
#
imagemagick.enabled=true

# [... ignorable snippet ...]
```

### Preparing the databases
__WARNING! Please understand that the following command is destructive, will replace any existing databases with fresh new ones, and then will proceed to populate them with the data stored in__ `src/main/db/tar`.
```
$> ant PG-db-full-update
```
Done.  
No really, it's done.

### Preparing the WAR
```
$> ant WAR-build
```
If it is the first time you use Maven on this machine, this could start the downloading of half a ton files... but it's perfectly fine and supposed to happen.  
When Ant and Maven finish their job and exit without errors, you're done.

### Deploying the WAR
This is the way I do it:  
* stop tomcat  
`sudo service tomcat6 stop`
* copy the WAR in `/var/lib/tomcat6/webapps`  
`sudo -u tomcat6 ant WAR-deploy`
* enter in tomcat land  
`cd /var/lib/tomcat6/webapps`
* unzip the WAR to get rid of some strange tomcat behaviours about having WARs sticking around, or removing them while it's up and running...  
`sudo -u tomcat6 unzip myportal.war -d myportal`
* delete the WAR  
`sudo -u tomcat6 rm myportal.war`
* go up one level  
`cd /var/lib/tomcat6`
* start tomcat and lurk the logs for problems  
`sudo service tomcat6 start && sudo -u tomcat6 tail -f logs/catalina.out`
* Beer!

## Part 3: how to update your Entando based application
(work in progress)