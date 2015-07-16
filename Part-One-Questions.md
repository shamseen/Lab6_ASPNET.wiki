**1. What method in what class gets called when you run your application and it displays its first page?**

The class is `public partial class Startup` in Startup.cs and the method is `public void Configuration(IAppBuilder app)`, which is defined in Startup.Auth.cs

**2. What port is your application running on?**

Running on port 55071.


**3. What methods get called when you click on the "About" and "Contact" menu items?**

Under the class `public class HomeController : Controller`, the methods `public ActionResult About()` and `public ActionResult Contact()` are called for 'About' and 'Contact' respectively.