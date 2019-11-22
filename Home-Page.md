# Description
This plugin will allow you to : 
* disable the my menu feature
* display the last updated objects inside the home page(be carefull if too many objectType are selected it can take time)
* display the description of an objectPage

<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage.png" style="width:95%" /> 


# How to configure it

* Click on the Homepage Tab

## Deactivate My menu
 
Check the checkbox in order to deactivate My menu (this will disable the my menu on the left menu(only enable after you save the configuration inside evolve designer) and the my menu inside the homePage)

## Display Description on an object on the Home Page

1. Check the checkbox in order to activate this feature, then select an object, its description will be displayed on the home page

## Display Last Modified Objects

Be carefull when using this feature, currently this feature will load all the instances of the objectType you select, this can represent a huge amount of data and cause issue on your website. 

2. Define a number of days, if the objects have been modified since the number of days, they will be displayed in the table. You can define one number and more separated with comma

3. You can display a link to an evolve page, define the url like this #/cwtype=index&cwview=index_portefeuilles_applicatifs&lang=fr if you want to stay in your website
and define the text that will be displayed  

4. Select the objectType that will be displayed

5. By default the modification date will be used to check if an object should be displayed, you can if you want another date property

6. You can use the custom display string 

<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage2.png" style="width:95%" />
<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage3.png" style="width:95%" /> 