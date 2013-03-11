# Entando plugin User Registration

***Installation and configuration of entando-plugin-jpuserreg***


<a id="toc"></a> ***Table of Contents***

- [Introduction](#intro)
	- [Target Audience](#target)
	- [Prerequisites](#prereq)
- [Overview 5](#oview)
	- [Technical specification](#tech)
	- [Packages](#packages)
	- [Installation in a development environment](#installdev)
	- [Installation in a production environment](#installprod)
- [Configuration](#config)
	- [Administration interface](#admin)
	- [Registration profiles](#regprof)
	- [Showlet configuration](#showcfg)

  
  

## <a id="intro"></a> Introduction


The purpose of this document is to provide a complete description of the Entando **User Registration** plugin whose code is
**entando-plugin-jpuserreg** (simply **jpuserreg** throughout this guide) for the Entando platform.

### <a id="target"></a> Target Audience


This document is intended for both administrators and developers who wish to explore the capabilities of the Entando Plugin User Registration and are considering a possible integration into a running production environment or in a Development Environment.

### <a id="prereq"></a> Prerequisites


In order to take maximum advantage from the present document, it is
necessary to have basic knowledge of the Java platform, the servlet
engine Apache Tomcat, PostgreSQL (or MySQL) DBMS and the Entando
platform.

Moreover, it's necessary to have read the [[Plugin Pattern]] and the documentation relative to the eventual dependencies of the present plugin; such dependencies will be declared in the next chapters.

[top](#toc)

## <a id="oview"></a> Overview


The User Registration plugin provides a set of showlets that allow the users of a portal to register themselves (and later to sign in) to the portal itself. This is accomplished with a number of showlets: **Login Form - With registration management**, **User Activation**, **User Reactivation**, **User Recover**, **User Registration**, *User Registration - With profile choice**, **User Suspension**. As for the administration area, you need to configure mail templates and a few other options that will be shown later.

The registration procedure requires the insertion of fields name, surname, language and email. When user provides required data, he receives an email with a link with a ticket valid for account activation. By ticket we mean a special code -called *token*- provided in form of a HTTP link that lets the users to interact with the registration system for a fixed amount of time.

Clicking on the link provided the user accesses to a page to finalize the registration procedure. During this procedure the user have to set the password. Upon completion the user has an account to access reserved area on portal.

The reactivation process allows the user to recover the password (if lost) or to reactivate an account, previously deactivated, redefining the password.

The password recovery procedure requires the user to provide the username or the email address from his/her profile on the portal. If the data provided are correct the user receives an email containing a link with a new ticket to update the password of the account.

Due to its nature, jpuserreg requires as a prerequisite two plugins: [[Manage User Profile | Entando plugin: Manage User Profile]] and [[Email Sender | Entando plugin: Email Sender]]. This information is relevant only for the installations in production environments: the administrator is required to *manually* provide the prerequisites. For further details on those plugins consult the respective manuals.

For installations in a development environment there are no problems because Maven takes care of the prerequisites automatically; though the plugin installation is not difficult at all, we are going to modify the system tables, so a backup of your database is highly recommended. Furthermore, you may be required to customize the scripts to your needs before installation.

For the purpose of the current document, a few Maven and Ant commands are shown: your IDE has probably the ability to execute those command for you in background.

### <a id="tech"></a> Technical specification


jpuserreg is a **pure** plugin, thus it neither affects the core of the system nor the existing functionality.


The module presents a set of interfaces for the Front-End. These interfaces do not contain any graphical element. In this way it's
possible to decorate them as you prefer. 

### <a id="packages"></a> Packages


jpuserreg directories are organized following the [Maven Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) as shown in the [[Plugin Pattern]].

### <a id="installdev"></a> Installation in a development environment


It is worth noting that the plugin installation is greatly changed from the previous releases (thank you, Maven!).

As always when it comes down to install new things, stop your servlet container before moving on.


Open the `pom.xml` of your project: locate the **dependencies** tag toward the end of the file, after the **build** tag; if the tag *dependencies* doesn't exist just create a new one just after the closure of *build*.

Add the following snippet inside the dependencies, having care to modify
the version to your needs:

```xml
            <dependency>
                <groupId>org.entando.entando.plugins</groupId>
                <artifactId>entando-plugin-jpuserreg</artifactId>
                <version>${entando.version}</version><!-- version. Don't remove this comment. -->
                <type>war</type>
            </dependency>
            <dependency>
                <groupId>org.entando.entando.plugins</groupId>
                <artifactId>entando-plugin-jpuserreg</artifactId>
                <version>${entando.version}</version><!-- version. Don't remove this comment. -->
                <type>zip</type>
                <classifier>misc</classifier>
            </dependency> 
```
  
  

At this point we update the project references with a simple `mvn clean process-resources`.

The last step is to update the database tables: if you have previously installed the `ant-contrib` package this is as easy as typing `ant PG-db-restore-plugins` from the terminal window; otherwise you have to update manually the tables, using your preferred DB management tool (e.g. PgAdmin).

  

To obtain the database scripts just go to Maven Central and locate the *misc* package of your plugin, selecting the correct version e.g.`entando-plugin-jpuserreg-3.0.0-misc.zip`. This file contains the scripts, namely `port.sql` and `serv.sql` for both MySQL and PostgrSQL DBMS.

You are done! You can verify the correct installation of the plugin going to the administration area and checking for the new item in the *Plugins* menu.

### <a id="installprod"></a> Installation in a production environment

From now we will use the name *myportal* when referring to your deployed Entando application or, in other words, to the artifact ID of the deployed portal.

All Entando plugins can be downloaded from the [Maven Central repository](http://search.maven.org/#search|ga|1|entando-plugin), just filter by code and by version.

To install jpuserreg in a production environment two files are needed:
[entando-plugin-jpuserreg-3.0.0.war](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jpmail/3.0.0/entando-plugin-jpmail-3.0.0-sources.jar)
and
[entando-plugin-jpuserreg-3.0.0-misc.zip](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jpuserreg/3.0.0/entando-plugin-jpuserreg-3.0.0-misc.zip);
we will refer to these file as WAR and ZIP package, respectively.

The WAR package might contain the dependencies of other plugins; when performing copy operations you may accidentally overwrite your previous customizations of the JSP files, so you are warmly recommended to create a backup of your installation.

> The integration activity must be performed after the servlet container has been stopped.

-   Install the plugins [[Email Sender | Entando plugin: Email Sender]] and [[Manage User Profile | Entando plugin: Manage User Profile]] in the production
    environment (consult the relative documentation for the correct
    procedure to follow), if they are not already present.

-   copy the contents of the folder `WEB-INF/lib` of the WAR package
    supplied in the folder `myPortal/WEB-INF/lib/` in production.

-   create the directory `myportal/WEB-INF/plugins/`. Copy the contents
    of the folder `WEB-INF/plugins/` of the WAR package in the folder
    `myPortal/WEB-INF/plugins/` in production.

-   copy the content of the directory `resources/plugins` of the WAR
    package into `myportal/resources/plugins/` within the servlet
    container.

-   update the Port database using the `port.sql` script, located in the
    `sql/[PostgreSQL|MySQL]` directory of the ZIP package. The 
    script has the *version* parameter set to *production*; change it to
    your needs in the unlikely case that the portal has a different
    value.

-   similarly update the Serv database using the *serv.sql* script
    located in the `sql/[PostgreSQL|MySQL]` directory of the ZIP
    package.


[top](#toc)

## <a id="config"></a>  Configuration


In a nutshell, to configure this plugin you have to create a profile type (or reuse one of your choice) and then configure the showlets accordingly. You have a number of administrative decisions to take and some email templates to prepare too, and this is just shown below.

### <a id="admin"></a> Administration interface


From the left panel of the of the administration area *Plugin* → *User* *Registration* → *Configure*.

Let's watch closely to the various administration sections:

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_m7bd29a38.png]]  
  


In **Info** you set the **Token Validity** or, in other words, the time in which the receiver has to confirm the registration before the expiration of the token itself; **Sender** allows to select the email address used by the system to notify the users.

  
  

In **Groups** and **Roles** we assign the new users to a specific group(s) and role(s).

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_m796182ec.png]]  
  
  

In user **Activation** and **Reactivation** we insert the email templates -one for each language of the portal - used for the various notifications (we show only the Activation section because they are identical).

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_m4f534ef8.png]]  
  
  

When composing the templates (as you may have noticed in the picture above) you have a small set of keywords surrounded by braces: **{name}**, **{surname}** and **{link}.**

{name} and {surname} are substituted with the name and the last name of the registering user, while {link} will be expanded with the HTTP link used to confirm the registration.

### <a id="regprof"></a> Registration profiles


For a newly created profile, to be considered as a possible candidate for the user registration process, it must contain an attribute with the role **jpuserprofile:mail** assigned to it. The name of the attribute is not really important because what triggers the user registration plugin later in the showlet configuration, is uniquely the role of the attribute. So if you want to reuse an existing profile make sure that condition above is met.

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_84cd9a2.png]]  


In the image below we have assigned the correct role jpuserprofile:mail to an attribute named email from the entity management of the User Profile plugin (please refer to the jpuserprofile documentation for further information). However we don't discuss about the configuration of the profile entities because it works in the same way of the content management.

  
  

### <a id="showcfg"></a> Showlet configuration


To conclude the configuration process you have to place the showlets, shown in the picture below, in the pages of choice. First we take a look of the showlets provided by this plugin (left menu → *Showlets*)

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_m1eba1366.png]]  
  
  

**Login form - with registration management**: it displays a sign in form with a link to edit the profile of the current logged user.

**User Activation**: this is where the user lands after having clicked on the verification token received in the mail.

**User Registration**: let the user to start the registration process.

**User Registration - with profile choice**: like the showlet above, with the difference that the user can choose his / her profile type among those made available.

**User suspension**: let the user suspend his / her own account.

**User Recover**: let the user retrieve access credentials by providing the correct username or email address.

**User reactivation**: this is where the user lands after having clicked on the verification token received by mail.

  

Now it's time to configure the page and select the frame where to place the showlets. Then you have to configure the **User Registration** showlet:

[[img/plugin-user-registration/Entando_User_Registration_plugin_html_m7dcee7d4.png]]  
  
  
 

As you can see this showlet was configured so that the new registered users will have a profile of type City dweller. Please remember that in the **Profile Type** select will be listed only those profiles that have an attribute configured with the role *jpuserprofile:mail*.

The configuration process ends with all the showlets placed in their respective pages; to test this plugin make sure in advance to have a properly configured and working jpmail plugin.


[top](#toc)