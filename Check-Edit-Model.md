## Description
Check if an object has the right number of associations, some unique property and can fill automatically some property


## ScreenShots

Incorrect Number of Association
<img src="https://raw.githubusercontent.com/nevakee716/CoffeeMaker/master/screen/checkEditModel1.png" alt="Drawing" style="width: 95%;"/> 

Automatic Property
<img src="https://raw.githubusercontent.com/nevakee716/CoffeeMaker/master/screen/checkEditModel2.png" alt="Drawing" style="width: 95%;"/>

## How to configure it

<img src="https://raw.githubusercontent.com/nevakee716/CoffeeMaker/master/screen/checkEditModelConfig.png" alt="Drawing" style="width: 95%;"/>

1. Select the view to configure
   
### Number of associations

2. You can define the maximum or/and minimum of associations on an objectPage.
For exemple a flow should only have one application sent and one application received

### Automatic Value

3. You can define a value to be automatically filled
the syntax is the same as the custom display string, you can also use the association like this 
<§application_20005_994692143§>

You can also use : 
- @currentIsoDate for the currentDate in ISO format.
- @currentDate for the currentDate in local format.
- @currentCwUserName for the current CwUser Name.
- @currentCwUserId for the current CwUser id.
- @currentTimeStamp for the current TimeStamp

If you use a tableComplexe to create an object using an objectPage, the association node is the node of the complexe table
Example :  
{label} (<§application_20005_994692143§>=><§application_20006_430592262§>