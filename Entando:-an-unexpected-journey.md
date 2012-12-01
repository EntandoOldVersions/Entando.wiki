# Entando: an unexpected journey
## My portal from scratch
### Intro
Hello, Trumbitta here. You can find me on [GitHub](http://github.com/trumbitta) or [Twitter](http://twitter.com/trumbitta).

So you heard about Entando and thought:

> Finally an enterprise portal framework which is at the same time powerful, extensible, and not [Liferay|Oracle Portal|WebSphere]-difficult to use!

But then you looked left, and then you looked right, and then you looked around and thought:

> Right. How do I am supposed to use Entando to get my new shiny portal up and running, **exactly**?

Hey! That's **exactly** the reason why I'm writing this guide for you to enjoy!

### Get this party started
Also known as *prerequisites*.

This journey through Entando is expecially tailored for a Linux development environment but if you know the moves, you could also follow me from a Mac OSX or Windows machine easily enough.

We will be using Entando 4, which comes with an awesome lot of improvements we'll take advantage of.

In your backpack, you will need:

* Maven 2.2.1
* Ant
* Ant-contrib
* OpenJDK 7
* Git *optional*
* PostgreSQL 9.1 *optional*
* MySQL 5+ *optional*
* Your favourite text editor and / or IDE

I use Sublime Text 2 and Eclipse, while the lead developer of Entando - Eugenio Santoboni - prefers Netbeans.

## From the archetype comes life
Here we go. Find yourself a comfortable spot in the filesystem, like:

    mkdir ~/entando/ && cd ~/entando

And create your new, barebones, portal bundled with the awesome Twitter Bootstrap:

    mvn archetype:generate -Dfilter=entando

If this is the first time you use Maven, first of all stop reading right now and go read an intro to Maven.

Maven will ask you the good 'ole questions, to which you'll answer like:

    Choose archetype:
    1: remote -> org.entando.entando:entando-archetype-portal-bootstrap (Generic Portal Archetype for Entando: an agile, modern and user-centric open source Portal platform.)
    2: remote -> org.entando.entando:entando-archetype-plugin-generic (Generic Plugin Archetype for Entando: an agile, modern and user-centric open source Portal platform.)
    3: remote -> org.entando.entando:entando-archetype-portal-generic (Generic Portal Archetype for Entando: an agile, modern and user-centric open source Portal platform.)
    Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains): :

    <Choose 1 or whatever number points to org.entando.entando:entando-archetype-portal-bootstrap>

    Define value for property 'groupId': : com.mydomain
    Define value for property 'artifactId': : myportal
    Define value for property 'version': 1.0-SNAPSHOT:
    Define value for property 'package': com.mydomain:
    Confirm properties configuration:
    groupId: com.mydomain
    artifactId: myportal
    version: 1.0-SNAPSHOT
    package: com.mydomain
    Y:

Then of course enter the root directory of `myportal`:

    cd myportal

Cool. Let's see if it worked:

    mvn clean jetty:run

Wait for Entando to boot up, initialize the embedded derby databases (more on databases later), and stuff. Then point your web browser to:

    http://localhost:8080/myportal/

You will see the placeholder home page, stating that **It Worked!**.

So we are ready to move on to the next checkpoint; but first be sure to stop Jetty:

    CTRL C

## Decide and compose
`entando-archetype-portal-bootstrap` comes with a handy page bundle, some showlet bundles, and a content bundle (`entando-content-generic`).

We'll see how to activate and use them in a minute, but before that it's now time to stop and think of what you need for the `myportal`.

As you may - and should - already know, Entando sports a bunch of key concepts: Content Types, Page Models, Showlets, and so on.

If you're familiar with Entando, you already know how to configure Content Types, manage Pages, put Showlets in place. Since version 4, using Bundles you can configure and customize your Entando based application even faster.

Adding a Bundle to `myportal` is as simple as inserting an XML snippet at the very top of the `dependencies` section of the `pom.xml`.

### Content Types


## Structure
### Home sweet home (Alabama)
### The other pages
### Taking care of the Content Types
### Searching
## Dressing
### Override at will
...
...