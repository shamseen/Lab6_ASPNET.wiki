**1. Explain the Default route in an MVC application (controller, action, id). Give an example controller name, action name, and a parameter.**

     routes.MapRoute(
         name: "Default",
         url: "{controller}/{action}/{id}",
         defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
    );

* The `name:` sets the name of the proper controller that needs to be called when a certain type of query string is passed. "Default" is like the `Main`(to program methods) or `Index` (of controllers) of routes. When someone accesses base website, like github.com, there is no query string in the URL to tell the code which controller and methods to access. In my example, the default was set to HomeController.

* The `url:` defines the way the URL should be formatted and what it calls. So once the base website is put in, all the other things that we passed. So in my example, the default route was calling the controller then action then parameters to pass into the action.

* The `defaults:` when nothing but the base class is passed, will set what controller to call, what action within that controller to invoke, and what specific parameters should be passed in.
The default controller (class) is `HomeController` and the Action (method) is `Index()`. The default ID (parameters) is set to `URLParameter.Optional` because it is not necessary to pass any values in, as `Index()` takes no parameters.

* In Part Two, I made a HelloWorldController with the actions `Index()` and `Welcome()`. In `Welcome()`, I made the ids `string name` and `int id = 1` (if no int was passed in, a 1 would be passed in by default).

**2. What are the default Controller and Action?**

Default controller is the `HomeController`, and the action is `Index()`.

**3. What are two different ways to reach action methods with two or more parameters? Describe how you would use each?**

Can pass in as a query string or as route data. Query strings by default are done like so: `website.com/Controller/Action?parameter1&parameter2&parameter3...`. The route data is adding a new `routes.MapRoute(...)` so you can pass in the URL as `website.com/Controller/Action/Parameter1/Parameter2...`
