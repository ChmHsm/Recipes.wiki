Android app about recipes (Content is in French for the moment) **containing two main activities**:
- A GridView Activity showing all the items (recipes) available.
- A per recipe Activity showing details for every recipe.

**Data is stored locally** in an SQLite database which you can download from app/src/main/assets/ (db is called "test"). The db is stored there because I needed initial data to be shipped with the App (this is very arguable because then the app would have redundant data).
The database contains **one table called "recipes"**, composed of **10 attributes**:
name, ingredients, preparation, time, cost, difficulty, image, author, aimer and _id. (aimer is french for like)

**The targeted versions are 16 (JellyBean) to 22 (Kitkat). To compile with 22.**

**What needs to be done (by order of priority):**
- A filtering functionality for the list activity, not by recipe name, rather by "liked", difficulty level (difficulty is on a 1 to 5 scale), time (to cook) and cost.
- An add Recipe functionality (to the local DB of course), a good way to do that is with a FloatingActionButton in the list activity.
- Strings-fr, strings-en and string-ar.
- For UI enhancement, I'm open for suggestions.