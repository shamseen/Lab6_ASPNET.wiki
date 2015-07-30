**1. Does the Search functions use a `GET` or a `POST`? Why?**
GET. Since the method is not actually modifying any data, only accessing/copying/filtering, it doesn't need to use POST.

**2. How does the controller filter the movie results?**
First, it copies all items in the database to a var. Then, it uses a Lambda expression to select movies that have the user-entered search string in the title. Then it uses another Lambda expression to select the movies that fall under the user-selected genre.  

**3. How does the controller know if the user just pressed the Filter button (or looking at all the movies)?**4

The helper method `@Html.BeginForm()` generates the HTML tags for a form; this waits for a certain input interaction to then call a method in the controller and reload the form. In my case, it waits for the Filter button to be pressed because the helper method is passed into a `@using` statement (in the Index view) which contains the code for a textbox (for search input) and the Filter button (input element with `type=  "submit"`) in the `@using`'s `{ }`s