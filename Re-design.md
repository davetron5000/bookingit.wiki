The current implementation is woefully tied up in generating the HTML version.  It wasn't clear to me at the time how this should work, so it's all quite hacked-up.

What's really needed is to separate the input from the output more cleanly.

Using something like pandoc won't work, since it doesn't know how to interpret my extensions for diffing git urls and the like.  It's also not clear how we could use that to manage assets that go with the book in all formats (e.g. images) or information for a particular output format.

But, we can use RedCarpet to "render" markdown into code that we can then turn into HTML (or perhaps just abandon its renderers entirely).

In general, we need to extend RedCarpet to handle our special git urls, and then defer all else to a special renderer:

![Overview](http://yuml.me/d85dea76.png) [Edit Diagram](http://yuml.me/edit/d85dea76)

The general theme seems to be:

1. Turn "bookingit enhanced markdown" into more standard markdown
2. Turn the standard markdown into some other format
3. Given that other format, assemble the results



