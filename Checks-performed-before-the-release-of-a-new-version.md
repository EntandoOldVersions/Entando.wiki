Releasing a new version of a software system is always a thrill.

Here they come some checks due before every new version can leave the warm and fuzzy staging repository:

# 1. First things first
Preparing and staging a good release candidate means that we **have to** build all the artifacts in the proper order.      
The same order applies to the subsequent testing process:
1. entando-core-engine
2. entando-core-webapp
3. entando-plugins-parent
4. entando-archetype-portal-generic
5. entando-archetype-plugin-generic

# 2. entando-core-engine
If we are checking a staged release candidate, the unit tests successfully passed. Two times.       
Thus, checking a staged entando-core-engine means using the other artifacts trying to spot some bugs of the core-engine.
## Other checks
* version in the POM

# 3. entando-core-webapp
Just like entando-core-engine, entando-core-webapp is a requirement for the other artifacts.
Thus, the checking process is pretty the same.
## Other checks
* version in the POM
* dependencies in the POM

# 4. entando-plugins-parent
