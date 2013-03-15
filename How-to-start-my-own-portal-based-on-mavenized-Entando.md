# How to start my own portal based on _mavenized_ Entando

>WARNING: this guide is currently under revision for the release of Entando 3.2

## Use case
I work at _My Company_, whose website is <http://www.mycompany.com/>

Before Entando v2.4.0, I was able to instantiate a portal `myNewPortal` from jAPS 2.0 entando. 

Now I want to do it with _mavenized_ Entando.

1. Create a new maven project and, when asked:
    * Use the `entando-archetype-portal-generic` archetype
    * `groupId` : `com.mycompany.projects`
    * `artifactId` : `myNewPortal`
    * `package` : `com.mycompany.projects.myNewPortal`
2. Check and edit `src/main/filters/filter-development.properties`
3. Check and edit `buildProperties.xml`
4. As always, restore / create your databases with `ant PG-db-full-update`

Done. You can:

* `mvn package` to get the war in development mode
* or `Run As --> Run on Server` if you use Eclipse Indigo
* or `mvn clean jetty:run` if you prefer Jetty

When you are ready to deploy, check and edit `src/main/filters/filter-production.properties` and launch `ant WAR-build`.