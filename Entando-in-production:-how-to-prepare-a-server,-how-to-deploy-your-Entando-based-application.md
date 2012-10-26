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
(Work in progress, check back in a few days)

## Part 2: how to deploy your Entando based application
This is the official recommended way to deploy an Entando based application in production.

You may find slightly to very different from your own best practices, and your are free to proceed as you wish.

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
```
$> ant PG-db-full-update
```
Done.  
No really, it's done.

__BTW, please understand that this command is destructive, will replace any existing databases with fresh new ones, and then will proceed to populate them with the data stored in__ `src/main/db/tar`.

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