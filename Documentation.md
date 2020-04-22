# Project goal
Create a Single Page Application (SPA) that allows you to search for movies by title and category and view movie details.

# My previous experience
* Building MVC webapp with .NET, Spring Boot and Node.js.
* CSS frameworks like Bootstrap, Bulma, Materialize.
* Vanilla JS.
* No experience with JS frameworks like Angular, Vue.js or React.

# Progress
## 20/04/2020
* Read about requirements and researched (1.5h)
* Built backend controller > service > repository logic (4h)
* **Problem:** I had no idea how keep dummy data static. Once I created repo or service object in controller, object was created each time controller was triggered, recreating IDs for Movie model.
* **Solution:** Built code first database, with Seed method for dummy data.
## 22/04/2020
* Updated DbInitializer (30min)
* **Problem:** Category Name did not show up page.
* **Solution:** Instead creating new Category entitis with Movies entities, I created Category entities first and then Movie entities.
* Update view (2min)

# How to solve (if had more time)
* Single Page Application
* Search w autocomplete

# Used Sources

# Technology used