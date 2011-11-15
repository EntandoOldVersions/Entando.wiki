# How to add some Plugins to my own portal based on _mavenized_ Entando
## Adding a Plugin which doesn't depend on other Plugins

### Use case
adding `entando-plugin-jpsurvey`, previously known as `jpsurvey`

1. Stop your servlet container of choice (Tomcat, JBoss, Jetty, ...)
2. Add `entando-plugin-jpsurvey` as a maven dependency
    * `groupId` : `org.entando.entando.plugins`
    * `artifactId` : `entando-plugin-jpsurvey`
    * `type` : `war`
3. Then add it again, with:
   * `type` : `zip`
   * `classifier` : `misc`

Just like this:

```xml
<!--
     The Plugin, with all its files and 
     entando-plugin-jpsurvey.jar in WEB-INF/lib
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpsurvey</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>war</type>
</dependency>

<!--
     SQL files, needed to complete the installation.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpsurvey</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>zip</type>
	<classifier>misc</classifier>
</dependency>
```
4. Almost done: you have to execute the queries for the database.
    * Take them from `src/main/sql/postgresql/*.sql` and execute them with _pgAdmin3_ or _psql_
    * Or you can use the brand new ant target `PG-db-restore-plugins`:
        * Install `ant-contrib` in your system (Ubuntu: `sudo apt-get install ant-contrib` . Others: <http://ant-contrib.sourceforge.net/>)
        * Check where you put the jar, and edit in `buildProperties.xml`, the property `ant-contrib.jar.path` . (Ubuntu: no need for configuration)
        * Launch @PG-db-restore-plugins@

Done. You can:

* `mvn package` to get the war
* or `Run As --> Run on Server` if you use Eclipse Indigo
* or `mvn jetty:run` if you prefer Jetty

The Plugin will be there.

h3. Adding a Plugin which depends on other Plugins

*Use case*: adding @entando-plugin-jpaddressbook@, previously known as @jpaddressbook@

Same as [[Wiki#Adding-a-Plugin-which-doesnt-depend-on-other-Plugins|above]], and the dependencies will be resolved and installed automatically.
Easy and #ftw!

h2. What if I want to write and test a new feature in my own portal?

h3. Writing and testing a feature which isn't using any Plugin

No panic. 
@entando-archetype-portal-generic@ comes with all the necessary to write and test your own feature.
If you want to do the testing in your IDE, just run @mvn clean process-test-classes@ (command line) or @ant Test-init@ (command line or Ant view in Eclipse Indigo), and then start JUnit as appropriate.
Else, you can run @mvn clean test@ (command line) or @ant Test@ (command line or Ant view in Eclipse Indigo).

h3. Writing and testing a feature wich does use one or more Plugins

Same as [[Wiki#Writing-and-testing-a-feature-which-isnt-using-any-Plugin|above]], but you have to add some dependencies as well.

* Say your are writing a feature that uses @entando-plugin-jpaddressbook@

<pre><code class="xml">
<!-- 
     For compile time, and with scope = provided because we need it only 
     at compile time (the real jar used at runtime comes within the 
     dependency of type = war)  
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpaddressbook</artifactId>
	<version>0.0.3-SNAPSHOT</version>
	<type>jar</type>
	<classifier>classes</classifier>
	<scope>provided</scope>
</dependency>

<!--
     Now, this is weird.
     If you want to test against a Plugin, you have to add the classes
     at scope = test for all of its dependencies.
     Quite sure this is a bug of Maven, or of Entando, or both.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpuserprofile</artifactId>
	<version>0.0.2-SNAPSHOT</version>
	<type>jar</type>
	<classifier>classes</classifier>
	<scope>test</scope>
</dependency>

<!--
     You added the sql files for runtime. 
     Now add the sql files for testing, but NOT with scope = test. 
     Otherwise they are not going to be resolved transitively.
     And this IS being a bug of Maven since 2005.
     http://jira.codehaus.org/browse/MNG-1378
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpaddressbook</artifactId>
	<version>0.0.3-SNAPSHOT</version>
	<type>zip</type>
	<classifier>misc-test</classifier>
</dependency>
</code></pre>

h2. How to port a Plugin from _basic_ Entando to _mavenized_ Entando

*Use case*: port @jpuserreg@ to _mavenized_ @jpuserreg@ 

* Have the project @entando-plugins-parent@
* Check dependencies: if @jpuserreg@ depends on another Plugin yet-to-be-ported, port that other Plugin first.
* Create a new maven module project under @entando-plugins-parent@
** Call it @entando-plugin-jppuserreg@
** Use the @entando-archetype-plugin-generic@ archetype
** @groupId@ : @org.entando.entando.plugins@
** @artifactId@ : @entando-plugin-jpuserreg@
** @package@ : @com.agiletec.plugins.jpuserreg@
** Configure the two additional properties:
*** @pluginCode@ : @jpuserreg@
*** @pluginName@ : @User Registration@

Under Eclipse there can be an error message at this point, stating that your new plugin can not be found.
Well, if you see it there, just refresh entando-plugins-parent and all goes fine.

* Place all the files from the _basic_ Entando Plugin, into the proper places of the _mavenized_ one, and do some minor adjustments:

|*@src/main/java/com/agiletec/plugins/jpuserreg@*|@src/com/agiletec/plugins/jpuserreg/**@|
|*@src/main/resources/japs-struts-plugin.xml@*|the contents of @src/jpuserreg_japs-struts-plugin.xml@| 
|*@src/main/resources/api/plugins/jpuserreg/aps@*|@WebContent/WEB-INF/plugins/jpuserreg/aps/api/apiMethods.xml@|
|*@src/main/resources/shortcuts/plugins/jpuserreg/apsadmin@*|@WebContent/WEB-INF/plugins/jpuserreg/apsadmin/shortcuts.xml@|
|*@src/main/resources/spring/plugins/jpuserreg/aps/@*|@WebContent/WEB-INF/plugins/jpuserreg/conf/**@|
|*@src/main/resources/spring/plugins/jpuserreg/apsadmin@*|@WebContent/WEB-INF/plugins/jpuserreg/apsadmin/conf/**@|
|*@src/main/sql/mysql/port.sql@*|the contents of @docs/jpuserreg/sql/mysql/portScript.sql@|
|*@src/main/sql/mysql/serv.sql@*|the contents of @docs/jpuserreg/sql/mysql/servScript.sql@|
|*@src/main/sql/postgresql/port.sql@*|the contents of @docs/jpuserreg/sql/postgresql/portScript.sql@|
|*@src/main/sql/postgresql/serv.sql@*|the contents of @docs/jpuserreg/sql/postgresql/servScript.sql@|
|*@src/main/tld/plugins/jpuserreg@*|@WebContent/WEB-INF/plugins/jpuserreg/aps/tld/*@ and @WebContent/WEB-INF/plugins/jpuserreg/apsadmin/tld/*@|
|*@src/main/webapp/resources/plugins/jpuserreg@*|@WebContent/resources/plugins/jpuserreg/**@|
|*@src/main/webapp/WEB-INF/plugins/jpuserreg@*|@WebContent/WEB-INF/plugins/jpuserreg/**@ excluding the spring files, the @api@ directory, all the @tld@ files and the file @shortcuts.xml@, placed elsewhere in one of the previous steps|
|*@src/test/java/com/agiletec/plugins/jpuserreg@*|@test/com/agiletec/plugins/jpuserreg/**@ changing all the packages and imports from @test.com.agiletec...@ to @com.agiletec...@, using the base test cases and config utils auto-generated by the archetype, and changing all the @extends@ accordingly.
Plus, if there are any old paths buried somewhere in the sources, change them accordingly.
Example: @admin/test/somefile.png@ may have become @/target/test/somefile.png@. You should *really* ask Wiz for counselling about it.|
|*@src/test/resources/spring/systemConfig.xml@*|this file should be valid as auto-generated by the archetype, just perform a quick check of its contents|
|*@src/test/sql/mysql/port.sql@*|the contents of @docs/jpuserreg/sql/mysql/portTestScript.sql@|
|*@src/test/sql/mysql/serv.sql@*|the contents of @docs/jpuserreg/sql/mysql/servTestScript.sql@|
|*@src/test/sql/postgresql/port.sql@*|the contents of @docs/jpuserreg/sql/postgresql/portTestScript.sql@|
|*@src/test/sql/postgresql/serv.sql@*|the contents of @docs/jpuserreg/sql/postgresql/servTestScript.sql@|

* Update all the jsps, changing the references to taglibs like: @[...omitted..]taglib prefix="jacmswpsa" uri="/WEB-INF/plugins/jacms/apsadmin/tld/jacms-apsadmin-core.tld"[...omitted..]@
  into references to taglibs like: @[...omitted..]taglib prefix="jacmswpsa" uri="/jacms-apsadmin-core"[...omitted..]@.
  Make sure to repeat for every taglib used in the jsps.
  I myself did this well with Eclipse built-in search and replace tool.

* Nice. Now update again all the jsps. Seriously.
  Your goal is to change all the occurences of @wpsf:<sometag>@ to @wpsf:<sometag> useTabindexAutoIncrement="true"@ *EXCEPT FOR* @wpsf:hidden@

* Open the @pom.xml@ of @entando-plugin-jpuserreg@ and edit:
** take a look to the _basic_ Plugin, in @lib/jpuserreg@: if there are any libs, then add them to the pom.xml as dependencies
** take a look wherever one goes to take a look at this, find out if @entando-plugin-jpuserreg@ depends on other Plugins, and add them as dependencies.
   You must add all of the following for every Plugin (do not copy-paste blindly. Check the version, at least):
<pre><code class="xml">
<!-- 
     To properly understand the following comments, remember we are editing the pom.xml for
     entando-plugin-jpuserreg. 
     Thus, "this Plugin" and "the Plugin" are always referred to entando-plugin-jpuserreg. 
-->

<!-- 
     This is for adding the proper files to a WAR based on Entando, using WAR overlay.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>war</type>
</dependency>

<!-- 
     This is for properly compile the sources during the development of the Plugin. 
     It's scope is "provided", thus it will be not included in a WAR based on Entando.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>jar</type>
	<classifier>classes</classifier>
	<scope>provided</scope>
</dependency>

<!-- 
     This is for having the sql scripts for production use, to a project based on Entando. 
     The Plugin itself won't use it, but will bring along the dependency when it's itself 
     added as a dependency to a project based on Entando. 
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>zip</type>
	<classifier>misc</classifier>
</dependency>		

<!-- 
     This is used at compile time for the tests.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>jar</type>
	<classifier>tests</classifier>
	<scope>test</scope>
</dependency>

<!-- 
     The same as above ("<classifier>misc</classifier>"), but the sql is for testing where 
     above is for production use.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<type>zip</type>
	<classifier>misc-test</classifier>
	<scope>test</scope>
</dependency>
</code></pre>

* Done!

Go try some mvn commands :)
  