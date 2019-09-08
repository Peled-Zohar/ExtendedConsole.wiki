The **_ExtendedConsole_** project was designed to provide easy-to-use solutions for problems I've found annoying over the years when creating .Net console applications.

However, it's other goal is to provide an easy-to-extend class - and to do that, I've had to create it's main public class, `ExConsole`, as a non-static class - so in order to use it, you will first have to create an instance of it.  
Having said that, it's only constructor is the default, parameterless constructor so it's still as simple as can be.

Once you've created your instance you can use it to write texts with inline color changes using the `Write` and `WriteLine` methods - for example `exConsole.WriteLine("Hello <c f='magenta'>world!</c>");`.  
Please note, however, that the markup parser is XML based, so any time you are using `ExConsole` to write to the console, you should make sure you don't write any text that can blow up when parsed as XML - a code line like this  `exConsole.WriteLine("1 < 2");` will throw a `System.Xml.XmlException` runtime exception.

Side by side with the **_ExtendedConsole_** project there's a project called _**UsingExtendedConsole**_ that contains simple code examples for how to use the different methods of the **_ExtendedConsole_** project.  
It shows how to use markup for writing to console, how to use menus, how to clear console lines and how to read and parse user input.