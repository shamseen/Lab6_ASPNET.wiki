**1. What is a shared view? Which shared view are you using in your application?**

A shared view is the template which all views in the app are going to be based on. In my application, it's _Layout.cshtml

**2. What is the ViewBag?**

The object that the controller stores data in to pass to the view. The View then generates an HTML page to show the user/browser based on the data in the ViewBag.

**3. What does the @Html directive do? What does the ActionLink method generate in your page?**

Renders the HTML element it is tagged in. The ActionLink method generates an anchor link for the element, including linked text, action to call, controller to call, object that contains the route parameters, and html elements.