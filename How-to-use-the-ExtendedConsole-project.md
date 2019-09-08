The **_ExtendedConsole_** project was designed to provide easy-to-use solutions for problems I've found annoying over the years when creating .Net console applications.

However, it's other goal is to provide an easy-to-extend class - and to do that, I've had to create it's main public class, `ExConsole`, as a non-static class - so in order to use it, you will first have to create an instance of it.  
Having said that, it's only constructor is the default, parameterless constructor so it's still as simple as can be.

Once you've created your instance you can use it to write texts with inline color changes using the `Write` and `WriteLine` methods - for example `exConsole.WriteLine("Hello <c f='magenta'>world!</c>");`.  
Please note that the markup parser is XML based, so any time you are using `ExConsole` to write to the console, you should make sure you don't write any text that can blow up when parsed as XML - a code line like this  `exConsole.WriteLine("1 < 2");` will throw a `System.Xml.XmlException` runtime exception.

To display a menu to the user and act upon the user's choice, you have two overloads to choose from.  
One takes in the items as simple strings, and the other takes them in as value tuples of string and action:

    var result = exConsole.Menu(
        "Please select an option from the menu:",
        false,
        "<c f='red'>Return</c>",
        "Do this",
        "Do that"
    );

Now you can get the value in `result`, which is the zero-based index of the option the user selected, and act upon it, using a `switch` or `if` statement.  

The other overload takes in the action to perform when the user selects an option:

    var result = exConsole.Menu(
        "Please select an option from the menu:",
        false,
        ("<c f='red'>Return</c>", null),
        ("Do this", DoThis),
        ("Do that" () => DoThat())
    );

This option also returns the zero-based index of the option the user selected.

### For more code samples:

Side by side with the **_ExtendedConsole_** project there's a project called _**UsingExtendedConsole**_ that contains simple code examples for how to use the different methods of the **_ExtendedConsole_** project.  
It shows how to use markup for writing to console, how to use menus, how to clear console lines and how to read and parse user input.