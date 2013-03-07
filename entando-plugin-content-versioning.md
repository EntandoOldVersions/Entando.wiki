# Entando plugin Content Versioning

***Installation and configuration of the Entando jpversioning plugin***

<a id="toc"></a> ***Table of Contents***

- [Introduction](#intro)
  - [Target Audience](#target)
  - [Prerequisites](#prereq)
  - [Resources](#resources)
- [Overview](#oview)
  - [Technical specification](#specs)
  - [Packages](#packages)
  - [Installation in a development environment](#installdev)
  - [Installation in a production environment](#installprod)
- [Content tracing](#tracing)
  - [Content revisions](#revisions)
  - [Resources](#resources)


##  <a id="intro"></a> Introduction


The purpose of this document is to provide a complete description of the  **Content Versioning Plugin** whose code is **entando-plugin-jpversioning** (simply *jpversioning* throughout this document) for the *Entando* platform.

###  <a id="target"></a> Target Audience

This document is intended for both administrators and developers who wish to explore the capabilities of the Entando Plugin Content Versioning and are considering a possible integration into a running production environment or in a Development Environment.

###  <a id="prereq"></a> Prerequisites

In order to take maximum advantage from the present document, it is necessary to have basic knowledge of the Java platform, the servlet engine Apache Tomcat, PostgreSQL (or MySQL) DBMS and the Entando platform.

Moreover, it's necessary to have read the [[Plugin Pattern]] document for the installation procedure and an explanation of the standard directory layout.

[top](#toc)

## <a id="oview"></a> Overview

The jpversioning allows to trace, and restore selectively, the versions of single contents. This plugin adds new administration interfaces related to the content tracking; the resources - here intended as attachments and images – receive a slightly different treatment: changes across the same element are not traced, instead a backup of all the deleted resources is kept.

Please also be aware that a resource referenced by older versions of the content cannot be deleted to avoid inconsistency on restore.

Though the plugin installation is not difficult at all, we are going to modify the system tables, so a backup of your database is highly recommended. Furthermore, you may be required to customize the scripts to your needs before installation.

For the purpose of the current document, a few Maven and Ant commands are shown: your IDE has probably the ability to execute those commands for you in background.

### <a id="specs"></a> Technical specification


jpversioning is a *pure* plugin, thus it neither affects the core of the
system nor the existing functionality.

### <a id="packages"></a> Packages


jpversioning directories are organized following the [Maven Standard Directory
Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) as shown in the [[Plugin Pattern]].

### <a id="installdev"></a> Installation in a development environment

It is worth noticing that the plugin installation is greatly changed from the previous releases (thank you, Maven!).

> As always when it comes down to install new things, stop your servlet container before moving on.


Open the `pom.xml` of your project: locate the *dependencies* tag toward the end of the file, after the **build** tag; if the tag **dependencies** doesn't exist just create a new one just after the closure of **build**.

Add the following snippet inside the dependencies, having care to modify the version to your needs:

```xml
    <dependency>
        <groupId>org.entando.entando.plugins</groupId>
        <artifactId>entando-plugin-jpversioning</artifactId>
        <version>${entando.version}</version>
        <type>war</type>
    </dependency>
    <dependency>
        <groupId>org.entando.entando.plugins</groupId>
        <artifactId>entando-plugin-jpversioning</artifactId>
        <version>${entando.version}</version>
        <type>zip</type>
        <classifier>misc</classifier>
    </dependency> 
```


At this point we update the project references with a simple `mvn clean process-resources`.

The last step is to update the database tables: if you have previously installed the `ant-contrib` package this is as easy as typing `ant PG-db-restore-plugins` from the terminal window; otherwise you have to update manually the tables, using your preferred DB management tool (e.g. PgAdmin).

To obtain the database scripts just go to Maven Central and locate the *misc* package of your plugin, selecting the correct version e.g. `entando-plugin-jpversioning-3.0.0-misc.zip`. This file contains the scripts, namely `port.sql` and `serv.sql` for both MySQL and PostgrSQL
DBMS.

You are done! You can verify the correct installation of the plugin going to the administration area and checking for the new item in the *Plugins* menu.

### <a id="installprod"></a> Installation in a production environment

From now we will use the name *myPortal* when referring to your deployed Entando application or, in other words, to the artifact ID of the deployed portal.

All Entando plugins can be downloaded from the [Maven Central repository](http://search.maven.org/#search|ga|1|entando%20plugin), just filter by code and by version.

To install jpversioning in a production environment two files are
needed:
[entando-plugin-jpversioning-3.0.0.war](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jpversioning/3.0.0/entando-plugin-jpversioning-3.0.0.war) and [entando-plugin-jpversioning-3.0.0-misc.zip](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jpversioning/3.0.0/entando-plugin-jpversioning-3.0.0-misc.zip); we will refer to these file as WAR and ZIP package, respectively.

The WAR package might contain the dependencies of other plugins; when performing copy operations you may accidentally overwrite your previous customizations of the JSP files, so you are warmly recommended to create a backup of your installation.

> the integration activity must be performed after the servlet container has been stopped.

-  copy the content of `WEB-INF/lib` directory of the WAR package, to `myportal/WEB-INF/lib/` directory.

-  Create the directory `myportal/WEB-INF/plugins/` if it does not exist.
  Copy the content of `WEB-INF/plugins/` directory of the WAR package, to `myportal/**WEB-INF/plugins/`.

-  Create the directory `myportal/resources/plugins/` if it does not exist. Copy the content of the directory `resources/plugins` of the WAR package into `myportal/resources/plugins/` within the servlet container.

-   update the Port database using the `port.sql` script, located in the `sql/[PostgreSQL|MySQL]` directory of the ZIP package. The sript has the *version* parameter set to *production*; change it to your needs in the unlikely case that the portal has a different value.

[top](#toc)

## <a id="tracing"></a> Content tracing


As stated before, this plugin does not have an administration interface for itself because its aim is to provide new options in the administration interfaces. However we access to its functionality through the usual left menu *Plugins* → *Versioning*

### <a id="revisions"></a> Content revisions


Selecting Content from the plugin menu we access to the history management

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_m3329cc7b.png]]  
  
  

What we have here is the usual search facility that allows the user to quickly locate the content of interest. For each content we are given the possibility to manage the various version by clicking on the description as well as some information, such as the date of the
modification the user which made the changes.


Clicking on the content description we access to the history of that
content

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_458ceb0c.png]]  


A note on the version number: provided that the content version has the pattern \<major\_number\>.\<minor\_number\>, a new version of the content always increases the minor number. The major number is incremented (and the minor number is set to zero) only when a content is
published.

You can restore the content to the wanted version by clicking the arrow icon, or delete the record (version numbers don't change in this case)

The administrator can visualize the content of a given version simply by clicking on the description.

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_m738fb568.png]]


This plugin adds the *History* section to the *Content Editing* page of the content administration interface:

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_50562f29.png]]


Newest versions are listed first. You can restore a previous version by clicking the yellow arrow. Please note that the restore action when confirmed, loads only a previous version of the content. You have to save your changes with the Save button to finalize the restore process. 
Naturally the version replaced is tracked by the plugin.


### <a id="resources"></a> Resources


Resource and Images are traced only when deleted. That is, if you edit a resource and change the file or the description your changes are not saved.

Resources are placed in a “recycle bin” so that they can be later restored only when deleted.

This recycle bin can be access from the left menu *Plugins* → *Versioning* → *Images* or *Attachments*

You can restore and delete permanently the resources using the arrow and the remove icons

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_5ee1ba9.png]]
  
  

The same concepts apply for the deleted attachments, whose management page is nearly identical to the image management page shown above.

[top](#toc)