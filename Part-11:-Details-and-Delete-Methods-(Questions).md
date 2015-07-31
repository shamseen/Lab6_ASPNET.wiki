**1. How does the application indicate that a movie is not found?**

Shows a view with a 404 Error. Basically the movie ID requested wasn't found in the database.

**2. How does the application confirm delete operations?**
The Delete link uses a `GET` method to find the movie with that ID in the database. If it's found, it will use the `POST` attribute (modified with an additional `ActionName("Delete")` parameter) on the `DeleteConfirmed` method to show a view to the user. This view asks for confirmation and shows the movie that was found in the database.

**3. How do you create and Action Method whose name does not match the Action URL?**
Have an HTTP verb, but with an additional parameter of `ActionName("[URL method"])` above the "mismatched" method. The following example the `POST` action for the `Delete` method now calls `DeleteConfirmed`.

    [HttpPost, ActionName("Delete")]
    public ActionResult DeleteConfirmed(int id){...}