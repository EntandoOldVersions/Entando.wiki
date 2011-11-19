# How to start a brand new Plugin
## Use case
I want to start a brand new Plugin: `entando-plugin-jpmyspecialthingy`

1. Have the project [entando-plugins-parent](https://github.com/entando/entando-plugins-parent)
2. We will assume that `entando-plugin-jpmyspecialthingy` doesn't need any other Plugin to get its job done
3. Create a new maven module project under `entando-plugins-parent`
    * Call it `entando-plugin-jpmyspecialthingy`
    * Use the `entando-archetype-plugin-generic` archetype
    * `groupId` : `org.entando.entando.plugins`
    * `artifactId` : `entando-plugin-jpmyspecialthingy`
    * `package` : `com.mycompany.plugins.jpmyspecialthingy`
    * Configure the two additional properties:
        * `pluginCode` : `jpmyspecialthingy`
        * `pluginName` : `My Special Thingy`
    * `entando-plugin-jpmyspecialthingy` is a Community Plugin, so you have to move it under `entando-plugins-parent/entando-plugins-community`.      
       That's because Official Plugins are produced and released by [Tzente Srl](http://www.tzente.com/) or by former maintainer [Agiletec Srl](http://www.agiletec.it/).
    * Now update the `entando-plugins-parent/pom.xml`.       
      Find:       
```xml
<modules>
.....
     <module>entando-plugin-jpmyspecialthingy</module>
.....
</modules>
```
     and add the new path:      
```xml
<modules>
.....
     <module>entando-plugins-official/entando-plugin-jpmyspecialthingy</module>
.....
</modules>
```

## Fine, now please show me how to add some other Plugins as dependencies of mine Plugin
Say you want to use entando-plugin-jpmail as a dependency.

1. Open the `pom.xml` of `entando-plugin-jpmyspecialthingy` and edit:       
   You must add all of the following for every Plugin you want to use as a dependency (do not copy-paste blindly. Check the version, at least):      
```xml
<!-- 
     To properly understand the following comments, remember we are editing the pom.xml for
     entando-plugin-jpmyspecialthingy. 
     Thus, "this Plugin" and "the Plugin" are always referred to entando-plugin-jpuserreg. 
-->

<!-- 
     This is for adding the proper files to a WAR based on Entando, using WAR overlay.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>1.5.0</version>
	<type>war</type>
</dependency>

<!-- 
     This is for properly compile the sources during the development of the Plugin. 
     Its scope is "provided", thus it will be not included in a WAR based on Entando.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>1.5.0</version>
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
	<version>1.5.0</version>
	<type>zip</type>
	<classifier>misc</classifier>
</dependency>		

<!-- 
     This is used at compile time for the tests.
-->
<dependency>
	<groupId>org.entando.entando.plugins</groupId>
	<artifactId>entando-plugin-jpmail</artifactId>
	<version>1.5.0</version>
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
	<version>1.5.0</version>
	<type>zip</type>
	<classifier>misc-test</classifier>
	<scope>test</scope>
</dependency>
```
2. Done!     
   Go try some mvn commands :)
