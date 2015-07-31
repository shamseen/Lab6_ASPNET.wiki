**1. What C# language feature manages validation?**
`System.ComponentModels.DataAnnotations`. Data Annotations are keywords that can be attached to a declaration of any property or class. This allows for validations of data including type, number range, characters, length, etc. Most useful for controlling user-input.

**2. What property tells you if the model has errors or not?**
`ModelState.IsValid` (bool)

**3. What Razor attributes help to generate error messages in the view?**
`@Html.EditorFor(..)` generates the input element and validation attributes with appropriate parameters (to validate for that specific property). `@Html.ValidationMessageFor(..)` shows the HTML for when user input doesn't match expected data type.