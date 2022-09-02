1. Click "details" under "Terminal CI (Build x64 Build x64 Release Dev) " in the CI results.
2. On the page that opens, click "View more details on Azure Pipelines".
3. Search the page for "artifacts" (note spelled with an i). You'll find a link labelled n artifacts produced where n is some number. Click that link.
4. This page is a bit fiddly. Find the table on the page, then switch to browse mode. Down arrow through the rows until you reach one labelled "drop", then hit right arrow.
5. In the menu that opens, down arrow to "download artifact" and press enter.
6. Extract the zip you downloaded. Inside the `drop\appx` folder, you'll find a `CascadiaPackage_0.0.1.0_x64.msix`. Rename it to a `.zip` and extract.
7. From that directory, run `WindowsTerminal.exe` to test `wt`, or `OpenConsole.exe` to test `conhost`.


This makes some assumptions that you already have the VCLibs installed and other dependencies, but for the most part it should work.