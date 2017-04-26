
## Adding to Umbraco

1. Download the [package zip file](https://github.com/Offroadcode/Sort-in-Place/blob/master/src/pkg/SortInPlace_1.0.0.zip).
2. In your Umbraco back office, navigate to Developer > Packages.
3. Click the "Install Local" icon in the upper right of the page.
4. Click on the "or click here to choose files" link.
5. In the opened file selection window, select the zip file you downloaded.
6. Accept the terms of use and hit "Install Package".
7. After Umbraco completes the installation, hit the "Finish" button.

## Configuring A Media Folder

8. After it reloads, navigate to Settings > Media Types.
9. Click on the "..." to the right of "Media Types" and select a "Media Type" and hit "Create".
10. Set up your media type with the name of your choice.
11. Add a new tab, such as "Content".
12. In that tab, click "Add property".
13. Name the property as you wish and click "Add editor". Select "List View - Media". Hit "Submit".
14. Select the gear icon next to "List View - Media".
15. Click "Add Layouts" under Layouts, add a name of your choice, and insert "/App_Plugins/SortInPlace/views/sortInPlaceView.html" in the Layout Path.
16. Remove the other list views if you don't wish to use them (We recommend at least removing "Grid").
17. Click "Submit", and then click "Submit" again on Property Settings dialog.
18. Click on "Permissions" icon in the upper right of the page.
19. Click "Yes - allow content of this type in the root."
20. Under "Allowed Child Node Types" click "Add Child" and select the node types you wish to permit under it.
21. Hit "Save".
22. In your Media tab, add a new folder of the type you've created.