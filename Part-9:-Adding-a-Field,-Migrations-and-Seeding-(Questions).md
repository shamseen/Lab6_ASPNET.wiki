**1. What is the method that creates the initial values in the database?**
In Migrations (folder) > Configuration.cs: `protected override void Seed(Lab6_ASPNET.Models.MovieDBContext context)`

**2. Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?**
The data would duplicate each time! Waaay too much memory would be taken up. Also, querying may be compromised if you're trying to update records but instead, a duplicate with the updates are added (old record would still exist, but obsolete). 

Records could already exist if it was manually entered using the browser, or code was inherited from another dev.

**3. What two methods must you run to migrate your database both forward and backward?**
In the Migration folder, there is a time-stamped .cs file for every update you do. There are `public override void Up()` and `public override void Down()`. These use methods to add, drop, or alter columns as you change your models.
