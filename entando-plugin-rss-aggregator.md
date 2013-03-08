# Entando plugin RSS Aggregator

***Installation and configuration of entando-plugin-jprssaggregator***


<a id="toc"></a> ***Table of Contents***

- [Introduction](#intro)
	- [Target Audience](#target)
	- [Prerequisites](#prereq)
- [Overview](#oview)
	- [Technical specification](#tech)
	- [Packages](#packages)
	- [Installation in a development environment](#installdev)
	- [Installation in a production environment](#installprod)
- [Configuration](#config)

 
  

## <a id="intro"></a> Introduction


The purpose of this document is to provide a complete description of the Entando **RSS Aggregator** plugin whose code is **entando-plugin-jprssaggregator** (simply **jprssaggregator** throughout this guide) for the *Entando* platform.

### <a id="target"></a> Target Audience


This document is intended for both administrators and developers who wish to explore the capabilities of the Entando Plugin RSS Aggregator and are considering a possible integration into a running production environment or in a Development Environment.

### <a id="prereq"></a> Prerequisites


In order to take maximum advantage from the present document, it is necessary to have basic knowledge of the Java platform, the servlet engine Apache Tomcat, PostgreSQL (or MySQL) DBMS and the Entando platform.

Moreover, it's necessary to have read the [[Plugin Pattern]] document for the installation procedure and an explanation of the standard directory layout.

[top](#toc)

## <a id="oview"></a> Overview


The Rss Aggregator converts the feeds of a specified URL into standard Entando contents. The RSS sources are organized in lists: each of the sources is periodically updated so to have the corresponding contents always synchronized. Once imported, the RSS feeds are Entando contents
in all respects and are treated in the same way of the others. Deleting the RSS channel does not result in the deletion of the imported contents.

Though the plugin installation is not difficult at all, we are going to modify the system tables, so a backup of your database is highly recommended. Furthermore, you may be required to customize the scripts to your needs before installation.

For the purpose of the current document, a few Maven and Ant commands are shown: your IDE has probably the ability to execute those command for you in background.

### <a id="tech"></a> Technical specification


The jprssaggregator plugin is classified as a **modification** because its installation overwrites the *LinkAttribute* manager bean.

### <a id="packages"></a> Packages


jprssaggregator directories are organized following the [Maven Standard
Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html) as shown in the [[Plugin Pattern]].

### <a id="installdev"></a> Installation in a development environment


It is worth noting that the plugin installation is greatly changed from the previous releases (thank you, Maven!).

As always when it comes down to install new things, stop your servlet container before moving on.

Open the `pom.xml` of your project: locate the **dependencies** tag toward the end of the file, after the **build** tag; if the tag **dependencies** doesn't exist just create a new one just after the closure of *build*.

Add the following snippet inside the dependencies, having care to modify the version to your needs:

```xml
            <dependency>
                <groupId>org.entando.entando.plugins</groupId>
                <artifactId>entando-plugin-jprssaggregator</artifactId>
                <version>${entando.version}</version><!-- version. Don't remove this comment. -->
                <type>war</type>
            </dependency>
            <dependency>
                <groupId>org.entando.entando.plugins</groupId>
                <artifactId>entando-plugin-jprssaggregator</artifactId>
                <version>${entando.version}</version><!-- version. Don't remove this comment. -->
                <type>zip</type>
                <classifier>misc</classifier>
            </dependency> 
```


At this point we update the project references with a simple `mvn clean process-resources`.

The last step is to update the database tables: if you have previously installed the `ant-contrib` package this is as easy as typing `ant PG-db-restore-plugins` from the terminal window; otherwise you have to update manually the tables, using your preferred DB management tool (e.g. PgAdmin).

To obtain the database scripts just go to Maven Central and locate the *misc* package of your plugin, selecting the correct version e.g. `entando-plugin-jprssaggregator-3.0.0-misc.zip`. This file contains the scripts, namely `port.sql` and `serv.sql` for both MySQL and PostgrSQL
DBMS.

You are done! You can verify the correct installation of the plugin going to the administration area and checking for the new item in the `Plugins` menu.

### <a id="installprod"></a> Installation in a production environment


From now we will use the name *myportal* when referring to your deployed Entando application or, in other words, to the artifact ID of the deployed portal.

All Entando plugins can be downloaded from the [Maven Central repository](http://search.maven.org/#search|ga|1|entando-plugin), just filter by code and by version.

To install jprssaggregator in a production environment two files are needed:
[entando-plugin-jprssaggregator-3.0.0.war](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jprssaggregator/3.0.0/entando-plugin-jprssaggregator-3.0.0.war)
and
[entando-plugin-jprssaggregator-3.0.0-misc.zip](http://search.maven.org/remotecontent?filepath=org/entando/entando/plugins/entando-plugin-jprssaggregator/3.0.0/entando-plugin-jprssaggregator-3.0.0-misc.zip);
we will refer to these files as WAR and ZIP package, respectively.

The WAR package might contain the dependencies of other plugins; when performing copy operations you may accidentally overwrite your previous customizations of the JSP files, so you are warmly recommended to create a backup of your installation.

Note: that the integration activity must be performed after the servlet
container has been stopped.

-   copy the content of the directory `WEB-INF/lib` of the WAR package
    into `myportal/WEB-INF/lib/` within the server container

-   make sure that the directory `myportal/WEB-INF/plugins/` exists
    otherwise create it. Copy the content of the directory
    `WEB-INF/plugins` of the WAR package into
    `myportal/WEB-INF/plugins/` within the server container

-   copy the content of the directory `resources/plugins` of the package
    into `myportal/resources/plugins/`

-   update the Port database using the `port.sql` script, located in the
    `sql/[PostgreSQL|MySQL]` directory of the ZIP package. The script
    has the *version* parameter set to *production*; change it to your
    needs in the unlikely case that the portal has a different value.

-   similarly update the Serv database using the `serv.sql` script
    located in the `sql/[PostgreSQL|MySQL]` directory of the ZIP
    package.

[top](#toc)

## <a id="config"></a> Configuration


To import RSS feeds from an external sources you have to configure (or use) a suitable content type. This content must have the following attributes:

-   a *Text* that holds the title of the feed

-   a *Hypertext* or *Text* that contains the body of the feed

-   a *Link* with the option *searcheable*="true" set, which contains
    the source URL

-   a *Monotext* attribute type to contain the ID of the source.

The following images shows a content type suitable for use by the plugin:

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_6ebcc88b.png]]  
  
  

As a side note, the role **jacm:title** attribute assigned to the *Title* attribute in the image above is *not* necessary for the plugin to work.

Once we have created the new content type or found a suitable one, we proceed with creation of the first channel left menu → *Plugins* → *RSS
Aggregator*

The welcome interface shown has the administration icons on the top right: the first on the left is the add a new channel icon and next to it the channel list:

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_m4f76bea4.png]]  
  
  

  
  

Click on the create new channel icon:

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_3691f1c8.png]]  
  
  

This interface is pretty straightforward; the only note is for the **Content Type** select: it shows only all those content types suitable to
be used by the RSS aggregator.


In the **Categories Management** section you can optionally add the category whose retrieved contents will belong to 

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_m7c287b81.png]]  
  
  

After saving the new channel configuration you are redirected to the
channel list interface:

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_m70d8e231.png]]  
  

The list gives the overall status of the channel and offers the possibility to manage the channel: to edit the channel properties just click on the description or to the *Edit* link; the other immediate possibilities includes the synchronization and the removal of the channel itself.


Upon completion of the channel creation process the aggregator starts
collecting RSS feeds. In the content management area you can now see the
newly imported contents

[[img/plugin-rss-aggregator/Entando_RSS_Aggregator_plugin_html_m147b86ae.png]]  
  
[top](#toc)