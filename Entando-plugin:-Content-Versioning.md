<!--
>WARNING: this guide is currently under revision for the release of Entando 4.1.1
-->

***This plugin track the different versions of a content, allowing the restoration of a previous state***

Add the following snippet inside the dependencies:

```xml
    <dependency>
        <groupId>org.entando.entando.plugins</groupId>
        <artifactId>entando-plugin-jpversioning</artifactId>
        <version>${entando.version}</version>
        <type>war</type>
    </dependency>
```

You are done! You can verify the correct installation of the plugin going to the administration area and checking for the new item in the *Plugins* menu.

## <a id="tracing"></a> Content tracing


As stated before, this plugin does not have an administration interface by itself because its aim is to provide new options in the administration interfaces. However we access to its functionality through the usual left menu *Plugins* → *Versioning*

### <a id="revisions"></a> Content revisions


Selecting Content from the plugin menu we access to the history management

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_m3329cc7b.png]]  
  
  

What we have here is the usual search facility that allows the user to quickly locate the content of interest. For each content we are given the possibility to manage the various version by clicking on the description as well as some information, such as the date of the
modification the user which made the changes.


Clicking on the content description we access to the history of that
content

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_458ceb0c.png]]  


A note on the version number: provided that the content version has the pattern \<major\_number\>.\<minor\_number\>, a new version of the content always increases the minor number. The major number is incremented (and the minor number is set to zero) only when a content is
published.

You can restore the content to the wanted version by clicking the arrow icon, or delete the record (version numbers don't change in this case)

The administrator can visualize the content of a given version simply by clicking on the description.

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_m738fb568.png]]


This plugin adds the *History* section to the *Content Editing* page of the content administration interface:

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_50562f29.png]]


Newest versions are listed first. You can restore a previous version by clicking the yellow arrow. Please note that the restore action when confirmed, loads only a previous version of the content. You have to save your changes with the Save button to finalize the restore process. 
Naturally the version replaced is tracked by the plugin.


### <a id="resources"></a> Resources


Resource and Images are traced only when deleted. That is, if you edit a resource and change the file or the description your changes are not saved.

Resources are placed in a “recycle bin” so that they can be later restored only when deleted.

This recycle bin can be access from the left menu *Plugins* → *Versioning* → *Images* or *Attachments*

You can restore and delete permanently the resources using the arrow and the remove icons

[[/img/plugin-content-versioning/Entando_Content_Versioning_plugin_html_5ee1ba9.png]]
  
  

The same concepts apply for the deleted attachments, whose management page is nearly identical to the image management page shown above.

[top](#toc)