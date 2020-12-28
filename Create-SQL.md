In SQL program, create Database group9.
Inside, run following query:

`
CREATE TABLE ingredients (
	id int NOT NULL IDENTITY(1,1) PRIMARY KEY,
	name VARCHAR(255),
	url VARCHAR(255),
	calories int
	);

CREATE TABLE recipes (
	id int NOT NULL IDENTITY(1,1) PRIMARY KEY,
	name VARCHAR(255),
	url VARCHAR(255),
	cookingMethod VARCHAR(255),
	time int
	);

CREATE TABLE ingredientsInRecipes (
	id int NOT NULL IDENTITY(1,1) PRIMARY KEY,
	recipeId int, 
	ingredientId int,
	FOREIGN KEY(ingredientId) REFERENCES ingredients(id) ON DELETE CASCADE,
	FOREIGN KEY(recipeId) REFERENCES recipes(id) ON DELETE CASCADE
	);
`