# Dictionary In C#

A C# dictionary is a generic collection of key-value pairs. The keys must be unique, but the values can be duplicated. Dictionaries are implemented as hash tables so their keys can quickly access them.

To create a dictionary in C#, you use the Dictionary<TKey, TValue> class, where TKey is the type of the keys, and TValue is the type of the values. For example, the following code creates a dictionary that can store strings as keys and integers as values:

`Dictionary<string, int> dictionary = new Dictionary<string, int>();`

You can add key-value pairs to a dictionary using the Add() method. For example, the following code adds two key-value pairs to the dictionary:

`dictionary.Add("one", 1);`
`dictionary.Add("two", 2);`