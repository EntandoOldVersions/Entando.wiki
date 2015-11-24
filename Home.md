![Entando Logo](http://www.entando.com/portal/resources/static/img/v5/logo.png?gh_wiki)

## ATTENTION! This wiki is useful up to version v.4.0 of Entando portal. If you wish to use  Entando v.4.2-TP1, our latest installment containing brand new features, you should refer to our newest wiki: [New Wiki](https://github.com/entando/entando-core/wiki)

[**Start here with Entando**](http://www.entando.com/portal/en/start_here.page)

--

Official website: [http://www.entando.com/portal/](http://www.entando.com/portal/)  
Community hub: [http://www.entando.com/portal/pages/en/homepage/community/]  (http://www.entando.com/portal/pages/en/homepage/community/)  
Latest release: [[v4.0.0 | latest release]] - [[(notes) | Notes for developers]]

## Some quick links and use cases:
* [[Entando: an unexpected journey. Or, my portal from scratch. | Entando: an unexpected journey]]
* [[How to start my own portal based on _mavenized_ Entando | How to start my own portal based on mavenized Entando]]
* [[How to add some Plugins to my own portal based on _mavenized_ Entando | How to add some Plugins to my own portal based on mavenized Entando]]
* [[What if I want to write and test a new feature in my own portal? | What if I want to write and test a new feature in my own portal?]]
* [[How to port a Plugin from _basic_ Entando to _mavenized_ Entando | How to port a Plugin from basic Entando to mavenized Entando]]
* [[How to start a brand new Plugin|How to start a brand new Plugin]]
* [[Checks performed before the release of a new version | Checks performed before the release of a new version]]

## General documentation
Document | Description
---------|------------
[[Migration from Entando 3.0 to 3.2 | Migration from entando 3.0.0 to 3.2.0]] | This step by step guide shows the procedure to port the core of your Entando 3.0 installation to version 3.2
[[Setup a Java development environment for the Entando Platform]] | The minimum hardware and software requirements
[[Entando in production: how to prepare a server, how to deploy your Entando based application]] | This step-by-step guide shows to system or network administrators how to setup a _basic_ server where to deploy your project.
[[The Entando model]] | This is an overall view of the model of the platform. Users, Groups, Contents etc. are introduced from an high level perspective, without going too deep in the subject.
[[Build an Entando portal]] | The material contained in this page resumes some of the concepts already seen in the Entando Model, to deepen subjects such as Pages, Contents and Widgets; the aim is to provide quick information to build a portal.
[[Pattern for application services creation and integration]] | This developers-oriented document shows the way and the conventions adopted to create Application Services in the Entando core.
[[Plugin Pattern]] | This guide explains how to create applications services in form of Entando plugins.
[[Entando Rest API Engine|Entando REST API Engine]] | This guide shows how to implement a REST based service

## Community plugins [(sources)](https://github.com/entando/entando-plugins-parent)

Plugin | Description
-------|-------------
[[Action Logger | Entando plugin: Action Logger]] | tracks all the operations performed in the administration area.
[[Content Versioning | Entando plugin: Content Versioning]] | tracks the different versions of a content, allowing the restoration of a previous state
[[Email Sender | Entando plugin: Email Sender]] | allows system services to send notification by email
[[LDAP | Entando plugin: LDAP Connector]] | allows to autenticate users from a LDAP server
[[Newsletter | Entando plugin: Newsletter]] | adds a nice newsletter service to your Entando installation
[[ RSS Aggregator | Entando plugin: RSS Aggregator]] | converts the feeds of a given URL into portal contents
[[RSS | Entando plugin: RSS]] | allows to serve the portal contents through RSS channels
[[Manage User Profile | Entando plugin: Manage User Profile]] | associates a customized profile to a standard Entando user
[[User Registration | Entando plugin: User Registration]] | let users register themselves to the portal and later to sign in
[[Web Dynamic Forms | Entando plugin: Web Dynamic Forms]] | allows administrators create dynamic forms in the portal
[[Address Book | Entando plugin: Address Book]] | creates an address book using the public users profiles of the portal and lets users add their own
[[Cas Client | Entando plugin: CAS Client ]] | authenticate users against a CAS server
Calendar | adds a calendar with the events of the day
Content Feedback | let users rate and comment portal contents
Content Workflow | let administrators create a precise process to follow in order to write and approve a new content
Fast Content Edit | allows administrator edit contents directly from the portal pages
My Portal Plus | let users arrange the widgets in a page with the drag and drop
Share With | let visitors share portal contents in their preferred social network
Widget Replicator | echoes the Widget contained in a given frame of a page in another page of the portal
Survey - Questionnaire | lets administrator create polls for the portal visitors
Avatar | let users associate an avatar taken from Gravatar to their portal account
Tag Cloud | adds a tag-cloud in the portal which contains the categories of the most-viewed contents
Content Types - Categories relations | establishes a relation between categories of a content and its content types
Faceted Navigation | enables faceted navigation of the portal contents organized by categories
GeoReferenced contents | adds geographic reference to portal contents
Image Map | adds a new attribute to the CMS which allows editors add images with clickable regions in contents
Photo gallery | adds a photogallery to the portal
Statistics | elaborates the statistical figures relative to portal pages and published contents
Token API | let users access Entando platform REST APIs through a security token
Front Shortcut | allows portal administrators to edit, configure and manage contents, services and pages directly from the front-end of the portal

## Ok, but I still need help!

Hey, we love to hear from you!  
**Just open an issue!**

Try to keep your wording clear and concise, and explain as much as you can about the problem you are facing.  
And please, try to always include useful info such as:

* Operative system name and version
* Java version
* Browser name and version
* IDE name and version
* Fool-proof description of how to reproduce your problem

Issue topics | Open it here
-----------------|-------------
Core: Java, XML, SQL | [entando-core-engine](https://github.com/entando/entando-core-engine/issues)
Core: Admin UI, Stock Widgets | [entando-core-webapp](https://github.com/entando/entando-core-webapp/issues)
Your own portals / applications: Bootstrap archetype | [entando-archetype-portal-bootstrap](https://github.com/entando/entando-archetype-portal-bootstrap/issues)
Your own portals / applications: Generic archetype | [entando-archetype-portal-generic](https://github.com/entando/entando-archetype-portal-generic/issues)
Plugins | [entando-plugins-parent](https://github.com/entando/entando-plugins-parent/issues)
Bundles | [entando-bundles-parent](https://github.com/entando/entando-bundles-parent/issues)
General discussions | [Entando starting point](https://github.com/entando/Entando/issues)