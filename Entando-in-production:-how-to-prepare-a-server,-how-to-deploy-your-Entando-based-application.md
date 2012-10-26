# Entando in production: how to prepare a server, how to deploy your Entando based application

## Intro
This guide is aimed at a well defined environment:

* Ubuntu 12.04 LTS - Server - @32bit
* Fresh install, no additions but openssh-server

BTW, we'll be very glad to review any proposed addition for different environments (and bug fixes for this environment, of course)!

### Conventions
* `myportal` will be the name of our fictional Entando based application
* `www.myportal.com` will be the [FQDN](http://en.wikipedia.org/wiki/Fully_qualified_domain_name) (minus the trailing dot) where our fictional Entando based application will be deployed at

## Part 1: how to prepare a server
(Work in progress, check back in a few days)

## Part 2: how to deploy your Entando based application
This is the official recommended way to deploy an Entando based application in production. 
You may find slightly to very different from your own best practices, and your are free to proceed as you wish.

Nonetheless, this way has been tested throughly in a number of deploys and proved itself to be well suited and sometimes also the smartest way to deploy an Entando based application.

### Gettin Ready
Put the sources of 