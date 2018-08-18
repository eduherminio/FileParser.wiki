# FileParser API (I)

FileParser provides their users with an API that makes parsing text files pretty straight-forward.

## [IParsedFile](https://github.com/eduherminio/FileParser/blob/master/FileParserSolution/FileParser/Interfaces/IParsedFile.cs)
This interface allows users to extract information from a parsed file, line by line. 

Objects implementing it are supposed to store internally the whole parsed file.


* ### `IParsedLine NextLine()`
Extracts next IParsedFile line, modifying it.

This means that a future `NextLine()` invocation will return following line, as it's usually desired.

* ### `IParsedLine PeekNextLine()`
Extracts next IParsedFile line, without modifying it.

This means that consecutive `PeekNextLine()` invocations will return the same information.

* ### `List<T> ToList<T>(string lineSeparatorToAdd = null)`
Returns remaining file items as a list, providing they're all of the same type.

If a `lineSeparatorToAdd` is selected, chosen string will be added after last item of every line.

* ### `int Count { get; }`
Returns the size (remaining number of lines) of IParsedFile.

* ### `bool Empty { get; }`
Returns true if IParsedFile has no remaining lines.

Using `Empty` intends to perform better than comparing `Count()` result against zero.