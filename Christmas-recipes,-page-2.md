## Feature Choose recipe:

A user can choose a recipe category from the dropdown list. Once the category is chosen, function createDropdownMenu(recipes, category) is called.

### function createDropdownMenu(recipes, category)  

The function chooses all the recipes of the passed category and creates a dropdown list from these recipes. To create a new option the function calls a function addTargetOption(name) for every recipe.
To clear the previous options from dropdown list "Choose recipe" the function calls a function  clearDropdownMenu(). 

### function addTargetOption(name) 

The function dynamically creates a new target option for select "Choose recipe" with passed recipe name.

### function clearDropdownMenu()

The function iterates all the options from the select "Choose recipe" and removes them.

## Feature Display recipe

Once the recipe is chosen from dropdown list "Choose recipe", the function displayRecipeInForm(recipeName) is called.

### function displayRecipeInForm(recipeName)

The function gets a recipe name as a parameter. It fetch all the information about this recipe (name, recipe description, image URL, alt for image) and display it in the form.

## Feature Save recipe to the local storage

Once Save button is clicked, the function saveRecipe is called.

### function saveRecipe()

The function collects all the information about the recipe from the form and creates a new object. Later, the function adds this object to the array of objects in the local storage. 

