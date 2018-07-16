# Search Trie Library Documentation

Welcome to the documentation. Here I will do my best to explain how to use this library and maybe some of how it works.

# Classes
Here I will describe some the classes found in the lib.


## `TernarySearchTrie<TKeyPiece, TValue>`

This class represents the main class of the Trie library and other classes inherit it as their base.

First of all, the class inherits from the `IDictionary` interface because it is intended to utilized as a `Key -> Value` map structure. An element of the Trie would be a for example a `string` and maybe we want to store `int`s as our values. To do such we would instanciate an instance of the class as such:

```csharp
var my_trie = new TernarySearchTrie<char, int>();
```

You see that we specify the type for `TKeyPiece` as a `char` and this is because a Trie relies on being able to break down a key into it's enumerable pieces so that the key can be placed in the structure.

Strings were one of the first types to be considered being placed in tries since their structure and their commonality resulted in a lot of reuse of the same word prefixes. The Trie data-structure takes advantage of that structure of the language the string is in to store them more efficiently. (see more on Trie's [here](https://en.wikipedia.org/wiki/Trie))

__Note:__ Currently Trie values corresponding to a particular `Key` are being stored as `IList<TKey>` objects. So adding multiple `Value`s for one `Key` results in both being found at that location. Likewise when a `Value` is intended to be removed, the coder must specify the `Key` and the `Value` to only remove that `Value`, otherwise if only the `Key` is specified, all of its `Value`'s will be removed along with the entry in the Trie for that `Key`.

## `PatternDictionary`



