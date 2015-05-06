###Msi Install Instructions###

If you build it yourself, then you can install using an MSI. You would do this if you are releasing multiple projects with the same dll. Think of it like a runtime. If you have a suite of ten apps that use it, why include the dll ten time when you can install it once.

Step 1 - Build the solution as described here: [Build Instructions]( https://github.com/rhyous/WPFSharp.Globalizer/wiki/Build-Instructions)

Step 2 - Locate the MSI files in the build directory.

Step 3 - Determine if you need x86 or x64 (you should have built the correct version)

Step 4 - Run the MSI.

The DLLs should now be installed in the GAC.
