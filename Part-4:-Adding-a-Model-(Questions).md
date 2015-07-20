**1. What is a `DbSet<Movie>`? (use the C# names "generics" and "collection")**

It is a collection of all the entities (movies) we'll be pushing to a database. It is non-generic because I am specifying the type of the object to pass into the collection (Movie).


**2. What is the `{get; set;}` syntax, and what does it do?**

Usually used in the declaration of a property in a class. It makes the property available to retrieve and alter outside of the scope of the class definition. Example:

     class Movie
     {
        public int ID { get; set; }
    }