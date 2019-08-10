# Summary
This is a simple explanation on how to take many C# scripts (files with the extension ``.cs``) and "turn" them into their intended files, be it a library, executable, or something else.

### CSC.exe
Each Windows computer that has Microsoft's .NET Framework v4.0 ought to have, also included, csc.exe, rather known as a C-sharp compiler. It doesn't feature above the language's version 5.0 though, so in cases, compiling will not work.

## Walkthrough
This walkthrough does not add ``csc.exe`` to the system path for the command prompt to use since compiling this may only need to be done once. Check this wiki's page for that particular explanation.

1. Locate the csc.exe path.
> For most Windows computers, the program is contained in the path:
> C:\Windows\Microsoft.NET\Framework\v4.0.30319\csc.exe
> Another solution to finding it through the Window file search.
2. Create a .bat file.
> Create a text file in an easily accessible directory (this example uses the ``desktop``). Next change it's extension to ``.bat``. If the OS option to rename the file extension is not enabled, then it can be done through the *cmd* prompt.
> One method for accessing cmd is pressing ``[Windows Key + R]``. Then enter ``cmd`` and OK.
> Once in cmd, enter these lines:
* ``cd %USERPROFILE%\Desktop\``
* ``move [file-name].txt [file-name].bat``
> Change [file-name] appropriately.
3. Open the .bat file with a text editor of your choice (or just Notepad).
* First enter the full path of csc.exe from step (1)
* Then enter these on the same line: 
* ``/target:library`` ; that's the output tShock plugins use.
* ``/recurse:[script].cs`` ; replace [script] with name.
* ``/reference:[file,[file,[...]]]`` ; replace [file] with reference name
4. On the second line of the .bat file, place ``Timeout 10``.
> This is to allow time to read the output and check for errors.
5. Now run the .bat file in the same directory as the .cs and reference files.