In SQL program, create Database group9.
Inside, run following query:

`CREATE TABLE ingredients (
	id int PRIMARY KEY,
	name VARCHAR(255),
	url TEXT,
	calories int
	);
CREATE TABLE recipes (
	id int PRIMARY KEY,
	name VARCHAR(255),
	url TEXT,
	cookingMethod TEXT,
	time int
	);
CREATE TABLE ingredientsInRecipes (
	id int PRIMARY KEY,
	recipeId int, 
	ingredientId int,
	FOREIGN KEY(ingredientId) REFERENCES ingredients(id) ON DELETE CASCADE,
	FOREIGN KEY(recipeId) REFERENCES recipes(id) ON DELETE CASCADE
	);`