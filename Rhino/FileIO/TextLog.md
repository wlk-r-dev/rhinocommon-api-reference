# TextLog

TextLog
TextLog class
Used for collecting text data

### Derived Classes:

Namespace: Rhino.FileIO

## Constructors (3)

TextLog()
Creates a text log that stores all text in memory. Use ToString on this version of the TextLog to get the text that we written
TextLog(IntPtr ptr)
TextLog(string filename)
Creates a text log that writes all text to a file. If no filename is provided, then text is written to StdOut

## Properties (1)

IndentSize
0: one tab per indent. >0: number of spaces per indent

## Methods (10)

Dispose()
Actively reclaims unmanaged resources that this instance uses.
Dispose(Boolean disposing)
For derived class implementers.
This method is called with argument True when class user calls Dispose(), while with argument False when the Garbage Collector invokes the finalizer, or Finalize() method.
You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.
Also, you must call the base virtual method within your overriding method.
NewCommandLine()
Returns a reference to a TextLog that prints to the Rhino command line. Each new command line reference holds its own indents.
PopIndent()
Decrease the indentation level
Print(String format,Object arg0,Object arg1)
Send formatted text to the text log
Print(String format,Object arg0)
Send formatted text to the text log
Print(String text)
Send text to the text log
PrintWrappedText(String text,Int32 lineLength)
Send text wrapped at a set line length
PushIndent()
Increase the indentation level
ToString()
If the TextLog was constructed using the empty constructor, then the text information is stored in a runtime string. The contents of this string is retrieved using ToString for this case
