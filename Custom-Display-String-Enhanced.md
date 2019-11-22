# Description
This feature modify the custom display string to be more flexible

# How to set the custom display string

This new custom display string keep all the feature of the standard custom display string

if you want a specific pop out use that syntax
<@{name}@> GDPR <#process_diagram_popout#>

If you put <@ @>, only the part inside will be clickable and drive you to the objectPage

If you put <#nameofthePopOut#>, this will create add the default icon, when clicking on it, it will open the popOut 

If you put <#HTML#nameofthePopOut#>, this will create an html element, when clicking it will open the popOut

## Options

Display default popout on custom display string :
if the {objectType}_diagram_popout exist, it will automatically add the pop icon

Default icon for custom display string : 
You can select the default icon that will be used 