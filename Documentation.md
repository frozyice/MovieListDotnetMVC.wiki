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

# How to solve
* Single Page Application

One of the Project requirement was to build SPA. I could solve this with JQuery, using a JS router. If controller gets triggered, it will call _layout.cshtml page. This page ase router ref to layout-routing.js. JS file will render the view. Tutorial that could help me is here: [https://www.c-sharpcorner.com/article/single-page-application-using-asp-net-mvc-and-jquery/](https://www.c-sharpcorner.com/article/single-page-application-using-asp-net-mvc-and-jquery/).
* Search with autocomplete

For filtering I could use to hide elements style.display = 'none' and show elements style.display = 'block'. Autocomplete filtering could be achieved with 'keyup' Event Listener.
# Used Sources
* https://nbarbettini.gitbooks.io/little-asp-net-core-book/content/chapters/mvc-basics/
* https://www.entityframeworktutorial.net/
* https://www.tutorialspoint.com/entity_framework/index.htm
* https://elanderson.net/2016/09/add-git-ignore-to-existing-visual-studio-project/
* https://docs.microsoft.com/en-us/ef/ef6/modeling/code-first/workflows/new-database

# Technology used
* .NET MVC pattern
* Entity Framework
* Bootstrap