## Feature Choose recipe:

A user can choose a recipe category from the dropdown list. Once the category is chosen, function createDropdownMenu(recipes, category) is called.

### createDropdownMenu(recipes, category)  

The function chooses all the recipes of the passed category and creates a dropdown list from these recipes. To create a new option the function calls a function addTargetOption(name) for every recipe.
To clear the previous options from dropdown list "Choose recipe" the function calls a function  clearDropdownMenu(). 

### addTargetOption(name) 

The function dynamically creates a new target option for select "Choose recipe" with passed recipe name.

### clearDropdownMenu()

The function iterates all the options from the select "Choose recipe" and removes them.