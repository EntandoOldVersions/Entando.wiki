# Migration from Entando 3.0.0 to 3.2.0

***Step-by-step guide to upgrade your existing 3.0.x installation to 3.2.0***

### Introduction


The purpose of this document is to provide all the information needed in
order to upgrade your installation of Entando 2.4.0 (or 2.4.0.1) to
Entando 3.0.0.0

### Target Audience


This document is intended for system administrators who want to upgrade
Entando installations.

### Prerequisites

In order to take maximum advantage from the present document, it is necessary to have basic knowledge about Apache Tomcat servlet container and the PosgreSQL or MySQL DBMS.

## Upgrade

### Concepts

This document is a step by step guide to update a base version of Entando 3.0.0 to the latest 3.2.0. Is a responsibility of the developers or the system administrators to port custom developments to the new portal.

Both version are managed with Maven so we are going to take advantage of its characteristics to make the transition process as smooth as possible; basically we are going to a) instantiate a new portal based on the latest version available b) make porting of the layout, showlets and models to the new portal. In other words we are about to create a new Entando portal with the look of the old version.

### Upgrading to Entando 3.2.0

For the purpose of the current documents we refer to **myPortal** as your existing installation of Entando 3.0.0 in a way that the databases used by such application are `myPortalPort` and `myPortalServ`.

With **oldPortal** and **newPortal** we intend the existing installation of myPortal and the new Entando 3.2.0 project we are going to create, respectively.

These two installations are going to share the same artifact ID so that *newPortal* is ready to use the existing databases.

Please note that this document refers to the upgrade *from Entando 3.0.0 to 3.2.0 only*: to update older versions please refer to the proper documentation to make incremental upgrade(s) until the version 3.0.0.
Furthermore, for the purpose of the current document we refer to both Entando versions 3.0.1 and 3.0.2 indistinctly.

Except when otherwise specified, the word **system** always refers to your Entando installation and not the underlying operating system. Before proceeding with the installation process you are strongly advised to make a full backup of both the system database and the installation directory.

Note: please make sure that the servlet container is not running.


1.  create a new project, in a directory of choice but different from the one where **myPortal** resides, with the same artifact ID name of the portal we are going to upgrade.

    This is typically done with the Maven command `mvn archetype:generate`; when asked for the name of the artifact type the same name of **myPortal**, in this case.

    *Do not restore the database! We are going to update the database tables manually*.

    Optionally Entando can be downloaded from SourceForge. How and what files are to be installed is beyond the scope of the present document.

2.  copy the content of the folder *oldPortal/src/main/webapp/WEB-INF/aps/jsp/models* into *newPortal/src/main/webapp/WEB-INF/aps/jsp/models*

3.  copy the content of the folder *oldPortal/src/main/webapp/WEB-INF/aps/jsp/showlets* into *newPortal/src/main/webapp/WEB-INF/aps/jsp/showlets*

4.  copy the content of the directory *oldPortal/src/main/webapp/resources/static* into *newPortal/src/main/webapp/resources/static*

5.  update the system database with the scripts provided below.

## Update scripts

### Postgres \*Port database

```sql

--SCRIPT DB POSTGRES PORT QUI

```


### Postgres \*Serv database

```sql

--SCRIPT DB POSTGRES SERV QUI

```

### MySQL \*Port database


```sql

--SCRIPT DB MYSQL PORT QUI

```


### MySQL \*Serv database


```sql

--SCRIPT DB MYSQL SERV QUI

```


