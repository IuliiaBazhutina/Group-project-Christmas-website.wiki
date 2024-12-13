## Feature Display saved recipes

### checkLocalStorage()

The function checks if there are saved recipes in the local storage. 
If there are saved recipes in the local storage, the function calls the function displayRecipes()to display saved recipes.
If local storage is empty the function calls the function addArticle to create a new article for a message that there is no saved recipes. A title and a text for the message are passed to addArticle as parameters.

### displayRecipes()

The function gets all the saved recipes from the local storage and iterates them. For every recipe the function calls the function addArticle and pass recipe's data (name, recipe, image, alt) as parameters.

### addArticle(name, recipe, image, alt) 

The function creates a new article dynamically and adds to the article the next elements: a title, a paragraph, an image, and an alt. The function gets name, recipe, image and alt as parameters and displays them in created title, paragraph, image and alt.

## Feature Clear My recipes

### clearRecipes()
The function clears the local storage and removes all the articles. Also, the function calls the function addArticle to create a new article for a message that there is no saved recipes. A title and a text for the message are passed to addArticle as parameters.
 