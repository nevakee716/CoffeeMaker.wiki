# Description
This feature modify the custom display string to be more flexible

# How to set the custom display string

This new custom display string keep all the feature of the standard custom display string and add new one,
if you want to test them quickly, use the layout custom display string simulator, it will also you to type your cds and directly see the result, it also show you all the possibility list below, your properties scriptname ....

`<@ @>`, only the part inside will be clickable and drive you to the objectPage

`<#nameofthePopOut#>`, this will create add the default icon, when clicking on it, it will open the popOut 

`<#HTML#nameofthePopOut#>`, this will create an html element, when clicking it will open the popOut

`<§nodeID§>`, this will display the associated object of the nodeID, if there is more than one object, they will be separated by a comma

`<§nodeID§count§>`, this will display the number of associated objects

`<?filter?HTML?>`, you can define filters, if the object match the html will be display, your html can contain all custom display string tag and will activate them (<#,...)

filter syntax is the following : 

`asset:operand:value#asset:operand:value....`

if you don't put any operand and value it will considered operand >, and value is 0

asset can be property type scriptname and nodeID

operand can be =, !=, >, <, In

Value is the value of the property

for lookup, you need to use the lookup id, it can obtain by pressing f12 in your navigator, and type cwAPI.mm.getProperty("objecttypescriptname","lookuppropertyscriptname").lookups

if your value is date, you can {@currentDate}-5d than will represent today date minus 5 days.

# Exemple

<@{name}@> <#click here to open the popout#application_diagram_popout#>
{name} <?nodeID?(<§nodeID§>)?>, if there is some associated object on the nodeID, they will be displa like that (a1,a2,a3)










## Options

Display default popout on custom display string :
if the {objectType}_diagram_popout exist, it will automatically add the pop icon

Default icon for custom display string : 
You can select the default icon that will be used 