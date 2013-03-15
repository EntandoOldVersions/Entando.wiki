# How to add some Plugins to my own portal based on _mavenized_ Entando

>WARNING: this guide is currently under revision for the release of Entando 3.2

## Adding a Plugin which doesn't depend on other Plugins

### Use case
Adding `entando-plugin-jpsurvey`, previously known as `jpsurvey`

1. Stop your servlet container of choice (Tomcat, JBoss, Jetty, ...)
2. Add `entando-plugin-jpsurvey` as a maven dependency
    * `groupId` : `org.entando.entando.plugins`
    * `artifactId` : `entando-plugin-jpsurvey`
    * `type` : `war`
3. Then add it again, with:
    * `type` : `zip`
    * `classifier` : `misc`
    * Just like this:

```xml
<!--
     The Plugin, with all its files and 
     entando-plugin-jpsurvey.jar in WEB-INF/lib
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpsurvey</artifactId>
	<version>${entando.version}</version>
	<type>war</type>
</dependency>

<!--
     SQL files, needed to complete the installation.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpsurvey</artifactId>
	<version>${entando.version}</version>
	<type>zip</type>
	<classifier>misc</classifier>
</dependency>
```

4. Almost done: you have to execute the queries for the database
    * Ask Maven to provide the necessary from the plugin dependencies: ```mvn clean process-resources```. Or let the IDE do it automatically.
    * Take them from `src/main/sql/postgresql/*.sql` and execute them with _pgAdmin3_ or _psql_
    * Or you can use the brand new ant target `PG-db-restore-plugins`:
        * Install `ant-contrib` in your system (Ubuntu: `sudo apt-get install ant-contrib` . Others: <http://ant-contrib.sourceforge.net/>)
        * Check where you put the jar, and edit in `buildProperties.xml`, the property `ant-contrib.jar.path` . (Ubuntu: no need for configuration)
        * Launch `PG-db-restore-plugins`

__IMPORTANT! READ THIS [ISSUE ABOUT SOME TYPES OF PLUGINS](https://github.com/entando/entando-plugins-parent/issues/3)__

Done. You can:

* `mvn package` to get the war
* or `Run As --> Run on Server` if you use Eclipse Indigo
* or `mvn jetty:run` if you prefer Jetty

The Plugin will be there.

## Adding a Plugin which depends on other Plugins
### Use case
Adding `entando-plugin-jpaddressbook`, previously known as `jpaddressbook`

Same as above, and the dependencies will be resolved and installed automatically.

Easy and FTW!