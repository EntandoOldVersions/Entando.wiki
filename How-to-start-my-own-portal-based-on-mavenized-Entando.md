# How to start my own portal based on _mavenized_ Entando


>Even if these instructions are perfectly valid you can check out [[a more comprehensive guide here. | Entando: an unexpected journey]]
<!--
>WARNING: this guide is currently under revision for the release of Entando 3.2
-->

## Use case
I work at _My Company_, whose website is <http://www.mycompany.com/>

Before Entando v2.4.0, I was able to instantiate a portal `myNewPortal` from jAPS 2.0 entando. 

Now I want to do it with _mavenized_ Entando.

1. Create a new maven project and, when asked:
    * Use the `entando-archetype-portal-generic` archetype
    * `groupId` : `com.mycompany.projects`
    * `artifactId` : `myNewPortal`
    * `package` : `com.mycompany.projects.myNewPortal`
2. Check and edit `src/main/filters/filter-development-unix.properties` (or `filter-development-windows.properties` for Windows machines)
3. Check and edit `buildProperties.xml`
 
At this point, _if and only if you have modified the filters to use a database different from the default one_ you have to backup (Administration Area > Tools > Database > Create a Backup) and create the database tables running the proper ant task e.g. `ant MySQL-db-create` or `PG-db-create`

Done. You can:

* `mvn package` to get the war in development mode
* or `Run As --> Run on Server` if you use Eclipse Indigo
* or `mvn clean jetty:run` if you prefer Jetty

When you are ready to deploy, check and edit `src/main/filters/filter-production.properties` and launch `ant WAR-build`.

<!--
>MODIFICATO: aggiunto procedura per il creare le tabelle in caso di modifica del filtro
-->
