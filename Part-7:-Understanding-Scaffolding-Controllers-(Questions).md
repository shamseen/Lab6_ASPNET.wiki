**1. Which HTTP verb is used to load the Edit form?**

GET

**2. Which HTTP verb is used to store updates?**

POST

**3. Name 4 Razor directives that can help build a form to edit an item in your model. Describe what each of them do.**

   * `@Html.EditorFor(..)` will generate an input element and store the input in a specified property. The input element itself will be determined based on the type of the property (e.g. a TextBox to take the Title of a movie).

   * `@Html.LabelFor(..)` will add a marked-up text that will act as a label for whatever you're trying to label. Text used will be the name of the property that is passed in as a parameter.

   * `@Html.AntiForgeryToken()` will generate a hidden token that will be checked by [ValidateAntiForgeryToken] in the controller's definition for that particular action method. If the two tokens match, then the action method will run. This prevents hackers from using a logged-in user to do significant actions without their knowledge (Cross-site request forgery attack).

   * `@Html.ValidateMessageFor(..)` will generate text to be the message that shows when a user has tried to enter an invalid value into an input element.
