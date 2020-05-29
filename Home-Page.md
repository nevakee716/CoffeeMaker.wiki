# Description
This plugin will allow you to : 
* disable the my menu feature
* display the last updated objects inside the home page(be carefull if too many objectType are selected it can take time)
* display the description of an objectPage
* display an indexpage
* display fav
* display role menu link

<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage.jpg" style="width:95%" /> 


# How to configure it

* Click on the Homepage Tab

## Deactivate My menu
 
Check the checkbox in order to deactivate My menu (this will disable the my menu on the left menu(only enable after you save the configuration inside evolve designer) and the my menu inside the homePage)

## Column

You can divide your home page into different column.
For each columns, you need to fullfill these option

<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepageexplanation.jpg" style="width:95%" /> 

### Name

Name of the column

### Order

Order of the Column

### Width 

Width of the Column, value are in percent (10%,90% for exemple)

## Displays

Inside your column, you can add displays.

A displays can have 6 differents types :
- Links In Box
- Favorite (can only be present one)
- Roles Bases Menu (can only be present once)
- Evolve View (Index Page)
- Description of An Object
- Last Modified Objects

### Name

Name of the Display

### Description

Help for you, to remember the purpose of your display

### Order

Order of the display

### Width

Width of the display, values can be like : 
- 20% (20% of the width of the column)
- 100px 
- 20vh (20% of the width of the browser)

### Height 

Height of the display, if you don't put any values, the display will be at the size of it's content
Value can be : 
- 100px
- 50vh

### Extendable

If you check this option, the name of the display will be displayed on top of the content of the display, and you will be able to extend the content to take more space.
When Extentable is check, if the display is extended it will take the size his content. if the display is collapse, it will take the height you set in the option height, if you didn't set height it will have a 0px height

### Collapse By default

Initial state of the display

### Use Accordeon Style

The display will have the style of the standard accordeon behaviour

## Links In Box

This will display image with link

### Alignement 

<img title="copyright https://css-tricks.com/snippets/css/a-guide-to-flexbox/" src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/alignement.jpg" style="width:95%" /> 

### Width of the Image

The image won't be crop or strech, if the pictures have different height size, the blocs will have different sizes

### Links

You can add as many links as you wants

### Links Display Text

Text to display below the picture

### Links URL of the picture

Url of the picture

### Target link

Target link to be brought to when clicking on the picture, if you want to use an evolve link on the same model, use this synthax  #cwtype=index&cwview=index_processus&lang=fr

## Last Modified Objects

Be carefull when using this feature, currently this feature will load all the instances of the objectType you select, this can represent a huge amount of data and cause issue on your website. 

2. Define a number of days, if the objects have been modified since the number of days, they will be displayed in the table. You can define one number or more separated with comma

3. You can display a link to an evolve page, define the url like this #/cwtype=index&cwview=index_portefeuilles_applicatifs&lang=fr if you want to stay in your website
and define the text that will be displayed  

4. Select the objectType that will be displayed

5. By default the modification date will be used to check if an object should be displayed, you can if you want another date property

6. You can use the custom display string 

<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage2.jpg" style="width:95%" />
<img src="https://github.com/nevakee716/CoffeeMaker/blob/master/screen/homepage3.jpg" style="width:95%" /> 

## Favorite

Will display the standard favorite boxes

## Roles Based Menu

Will Display the standard View with are associated to a cw_roles via has on menu

## Evolve View

Will display the content of an indexPage
If you use diagram, please set an height for the display

## Description of an Object

It will display the description of an object
