The true power of the **_ExtendedConsole_** project is how easy it actually is to extend it.

It's specifically designed for extensibility - simply add whatever you need as extension methods to the `ExConsole` class.

This is one of the main reasons why I've chosen to design the **_ExtendedConsole_** project as a single public main class that only supports writing to the console, and have all the other functionality in extension methods, grouped to different classes for easy maintenance.

For example, suppose you want to get `float` values from your users - all you have to do is add an extension method to the `ExConsole` class for reading user input and parsing it as `float`, and you can use the already existing extension methods in the `ExConsoleRead` as a template for that.

Such a method can be as simple as this:

    public static float ReadFloat(this ExConsole self, string title)
    {
        return ExConsoleRead.ReadUntilConverted(
            self,
            title,
            title,
            str => (float.TryParse(str, out float res), res)
        );
    }

If you have a type that can be parsed from a single string, you can use the `ReadUntilConverted<T>`, `ReadStruct<T>` or `ReadClass<T>` methods to parse user input into your own types - as long as you can provide a method that can take in a `string` and return a `(bool, T)` - which shouldn't be too hard to do, as shown in the already existing read methods.

