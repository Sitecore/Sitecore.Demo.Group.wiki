# Exercise 6

In this exercise, we will add an additional site to the solution to support a complex multi-site and multi-language scenario.

## Adding an additional site

* Create new language: swedish: sv-SE
 - discuss the ability to create multi-language sites in Habitat (show supported languages on site root)

* Switch to Swedish
* Create new Home page "Sweden" under /Sitecore/Content/Group
 - Update fields with swedish text
 - Publish
 - Show ability to navigate to group.dev.local/sv-SE/Sweden

* Add Swedish version to /Sitecore/Content/Group
  - Update fields
 
* Create hosts domain: sweden.dev.local
* Create IIS binding: sweden.dev.local
* Add <site> to  /App_Config/Include/Project/Sitecore.Demo.Group.config
 - set targetHostName="sweden.$(rootHostName)"
	startItem="/Sweden"
    hostName="sweden"
    language="sv-SE"
 - Navigate to sweden.dev.local

* Set dictionaryAutoCreate="true" and database="master"
* C:\Projects\Sitecore.Demo.Group\src\Project\Group\code\
      <site name="sweden">
        <patch:attribute name="database">master</patch:attribute>
        <patch:attribute name="dictionaryAutoCreate">true</patch:attribute>
      </site>
 - Navigate to sweden.dev.local
 - See the dictionary items automatically creating

* Copy final layout from /Sitecore/Content/Group/Home to /Sitecore/Content/Group/Sweden
  
* Move /Sitecore/Content/Group/Home/_Local to Global
* Translate teasers

* Clone About and Operations
* Change settings on /sitecore/content/Group/Settings/Datasources/pageteaser
* Change datasources on front page operations
