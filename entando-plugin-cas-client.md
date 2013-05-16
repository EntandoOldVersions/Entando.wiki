
**Entando plugin CAS Client**

***Installation and configuration of the Entando jpcasclient plugin***

<a id="toc"></a> ***Table of Contents***

- [Introduction](#intro)
  - [Target Audience](#target)
<<<<<<< HEAD
  - [Prerequisites](#prereq)
- [Overview](#oview)
  - [Technical specification](#tech)
=======
	- [Prerequisites](#prereq)
- [Overview](#oview)
	- [Technical specification](#tech)
>>>>>>> 9579259... Created entando plugin cas client (markdown)
	- [Packages](#packages)
	- [Installation in a development environment](#installdev)
	- [Installation in a production environment](#installprod)
- [Configuration](#config)
- [Login widget](#lowig)

  
  

## <a id="intro"></a> Introduction


The purpose of this guide is to provide a complete description of the
<<<<<<< HEAD
**Entando CAS Clientplugin** whose code is **jpcasclient** for the
=======
*Entando CAS Client**p**lugin* whose code is *jpcasclient* for the
>>>>>>> 9579259... Created entando plugin cas client (markdown)
*Entando* platform.

### <a id="target"></a>  Target Audience


This guide is intended for both administrators and developers who
wish to explore the capabilities of the Entando Plugin CAS Client and
are considering a possible integration into a running production
environment or in a Development Environment.

### <a id="prereq"></a> Prerequisites


In order to take maximum advantage from the present guide, it is
necessary to have basic knowledge of the Java platform, the servlet
engine Apache Tomcat, PostgreSQL (or MySQL) DBMS and the Entando
platform.

<<<<<<< HEAD
Moreover, it's necessary to have read the [[Plugin Pattern]] for the installation procedure and an explanation of
=======
Moreover, it's necessary to have read the *Developer's Guide -
Plugins***guide for the installation procedure and an explanation of
>>>>>>> 9579259... Created entando plugin cas client (markdown)
the standard directory layout.

[top](#toc)

## <a id="oview"></a> Overview


The CAS Client plugin provides authentication against an external
[CAS](http://www.jasig.org/cas/community) authentication
server (a quickstart tutorial can be found
[here](https://wiki.jasig.org/display/CASUM/Demo)). The authentication
process is changed in that after the user has been validated by the CAS
server the Entando user with the same username will be loaded (along
with his permissions) otherwise it will be created on the fly with no
permissions. This behaviour is different from the previous version of
the plugin which required the same user to exist in both the CAS server
and the Endando portal (however passwords were not required to match).

This plugin adds a new widget used to authenticate to an external CAS
server. This widget can coexist with the usual login widget which
obviously does not authenticate against CAS.

On every logout the current user is purged from both CAS and Entando
session.

Though the plugin installation is not difficult at all, we are going to
modify the system tables, so a backup of your database is highly
recommended. Furthermore, you may be required to customize the scripts
to your needs before installation.

For the purpose of the current guide, a few Maven and Ant commands
are shown: your IDE has probably the ability to execute those commands
for you in background.

### <a id="tech"></a> Technical specification


jpcasclient is a **modification** plugin, because we have to change the
`web.xml` of the application.

<<<<<<< HEAD
### <a id="packages"></a> Packages

jpcasclient directories are organized following the [Maven Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
as shown in the [[Plugin Pattern]].
=======
### <a id="installdev"></a> Packages

jpcasclient directories are organized following the [Maven Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
as shown in the *Developers guide – Plugin**document*.
>>>>>>> 9579259... Created entando plugin cas client (markdown)

### <a id="installdev"></a>  Installation in a development environment


It is worth noting that the plugin installation is greatly changed from
the previous releases (thank you, Maven!).

As always when it comes down to install new things, stop your servlet
container before moving on.

Open the `src/config/web.xml` and add the following filter declarations:

```xml
       <!-- CAS logout // start --> 
        <filter> 
            <filter-name>CAS Single Sign Out Filter</filter-name> 
            <filter-class>
                com.agiletec.plugins.jpcasclient.aps.filter.CasSingleSignOutFilter
            </filter-class> 
        </filter> 
        <filter-mapping> 
            <filter-name>CAS Single Sign Out Filter</filter-name> 
            <url-pattern>/*</url-pattern> 
        </filter-mapping> 
        <!-- CAS logout // end -->
```

Open the `pom.xml` of your project: locate the `<dependencies>` tag toward
the end of the file, after the `<build>` tag; if the dependencies tag
does not exist just create a new one just after the closure of the
build tag.

Add the following snippet inside the dependencies:

```xml
    <dependency>
        <groupId>org.entando.entando.plugins</groupId>
        <artifactId>entando-plugin-jpcasclient</artifactId>
        <version>${entando.version}</version><!-- version. Don't remove this comment. -->
        <type>war</type>
    </dependency>
```

You are done! You can verify the correct installation of the plugin
going to the administration area and checking for the new item in the
*Plugins* menu.

[top](#toc)

## <a id="installprod"></a> Installation in a production environment


From now we will use the name *myportal* when referring to your deployed
Entando application or, in other words, to the artifact ID of the
deployed portal.

All Entando plugins can be downloaded from the [Maven Central repository](http://search.maven.org/#search%7Cga%7C1%7Centando-plugin), just filter by code and by version.

To install jpcasclient in a production environment the file 
[entando-plugin-jpcasclient-3.2.0.war](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jpcasclient/3.2.0/entando-plugin-jpcasclient-3.2.0.war)
is needed; we will refer to this file as WAR package.

The WAR package might contain the dependencies of other plugins; when
performing copy operations you may accidentally overwrite your previous
customizations of the JSP files, so you are warmly recommended to create
a backup of your installation.

Note: that the integration activity must be performed after the servlet
container has been stopped.

-   copy the content of *WEB-INF/lib* directory of the WAR package, to
    *myportal/WEB-INF/lib/* directory

-   create the directory *myportal/WEB-INF/plugins/* if it does not
    exist. Copy the content of *WEB-INF/plugins/*directory of the WAR
    package, to *myportal/WEB-INF/plugins/*

-   copy the content of *resources/plugins* directory of the WAR package
    to *myportal/resources/plugins/* directory

[top](#toc)

## <a id="config"></a> Configuration


The configuration of the plugin is accessed form the left panel in the
administration area Plugins → CAS Client → Configuration

<<<<<<< HEAD
[[img/plugin-cas-client/Entando_CAS_Client_html_m372aa630.png]]  
=======
![](Entando_CAS_Client_html_m372aa630.png]]  
>>>>>>> 9579259... Created entando plugin cas client (markdown)
  
  

The **Active** checkbox is the *Status* section is used to toggle
authentication on/off.

In the *Configuration* section:

**CAS Server Login URL** is the URL of the login page of the CAS server.
The system will use this address every time users must insert their
credentials.

A possible example of CAS server login page:
<<<<<<< HEAD
`https://192.168.0.115:8443/cas/login`
=======
*https://192.168.0.115:8443/cas/login*
>>>>>>> 9579259... Created entando plugin cas client (markdown)

**CAS Server Logout URL**is the URL of the logout page of the CAS
server. The system will use this address to perform the logout from both
the CAS and Entando portal.

A possible example of CAS server logout page:
<<<<<<< HEAD
`https://192.168.0.115:8443/cas/logout`
=======
*https://192.168.0.115:8443/cas/logout*
>>>>>>> 9579259... Created entando plugin cas client (markdown)

**CAS Server Validate URL**is the URL of the CAS page used for
validation

A possible example of CAS server validation page:
<<<<<<< HEAD
`https://192.168.0.115:8443/cas/validate`
=======
*https://192.168.0.115:8443/cas/validate*
>>>>>>> 9579259... Created entando plugin cas client (markdown)

**Portalbase URL** is the base URL of the Entando portal to be
used for building CAS links

<<<<<<< HEAD
A possible address would be `http://192.168.1.115:8080`
=======
A possible address would be *http://192.168.1.115:8080*
>>>>>>> 9579259... Created entando plugin cas client (markdown)

**Page for non authorized users** is the code of the page for those
users who have successfully authenticated to the CAS server but are not
yet permitted to access.

**Realm** the value specified is given to CAS authenticated users whose
principal have no domain extension assigned by the CAS server

## <a id="lowig"></a> Login widget


Administrators place the **Login – with CAS** widget in a page of choice
or swapped with the standard login

<<<<<<< HEAD
[[img/plugin-cas-client/Entando_CAS_Client_html_757ac9c7.png]]  
=======
![](Entando_CAS_Client_html_757ac9c7.png]]  
>>>>>>> 9579259... Created entando plugin cas client (markdown)
  

The login widget is used to enforce CAS authentication and requires no
configuration: if the portal is going to support CAS authentication
<<<<<<< HEAD
only, the standard login widget should not be not used.  

The administration area login page has a link to the CAS server login
page, as shown in the picture below:

[[img/plugin-cas-client/Entando_CAS_Client_html_287b68d.png]]  
=======
only, the standard login widget should not be not used. However the
standard login widget has a link to the CAS server login page:

![](Entando_CAS_Client_html_287b68d.png]]  
>>>>>>> 9579259... Created entando plugin cas client (markdown)
  


The login process is as follows: the Login with CAS widget has a link to
the CAS server: at this point users are required to enter their CAS
credentials. Upon a successful login users are redirected back to the
<<<<<<< HEAD
Entando portal with a welcome message and some login information: in this
respect the widget behaves the same of the standard login widget.
  
[top](#toc)
=======
Entando portal with a welcome message and some login information.

As always, widget contain not graphical decoration: in the image below
the “raw” widget displays the login link to the CAS server:

![](Entando_CAS_Client_html_3c04e233.png]]  
Then, upon authentication:



![](Entando_CAS_Client_html_4cb9d50b.png]]  
  
  
[top](#toc)
  
 
>>>>>>> 9579259... Created entando plugin cas client (markdown)
