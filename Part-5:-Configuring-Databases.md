**1. How does your DbContext derived class find the database?**

It finds the database using a connection string, where we specify the file path for the database.


**2. Where are ConnectionStrings stored?**

They are stored in the Web.config file off the root project directory.


**3. What is the format for a connection string?**

* Naming the connection the same as the context you're connecting to, so mine was MovieDBContext: `<addname="MovieDBContext"`

* There are several key/value pairs for the actual connectionString attribute. `connectionString=`
   * database name: `"Data Source=(LocalDB)\v11.0;`      
   * path for the mdf file (holds db schema and data): ` AttachDbFilename=|DataDirectory|\Movies.mdf;`
   * whether there needs to be a login to access the database: `Integrated Security=True"`

* The name of the provider service for this database: `providerName="System.Data.SqlClient"/>`

So the whole thing is 
     `< add name="MovieDBContext"`
       `connectionString="Data Source=(LocalDB)\v11.0; AttachDbFilename=|DataDirectory|\Movies.mdf; Integrated Security=True"`
       `providerName="System.Data.SqlClient"`
     `/>`