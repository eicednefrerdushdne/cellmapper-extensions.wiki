Beyond the primary functionality of triangulating towers, the website extension attempts to provide improvements and fix annoyances.

## Right-click menu additions ##
* Copy Coordinates
* Open in AntennaSearch.com
* Improves `Open in Google Maps` link to place a pin where you right-clicked.

![image](https://user-images.githubusercontent.com/98231591/150723424-df4593a2-1c04-4dc6-8d3b-613cba9ccb43.png)

## Small Cell Filtering ##
Small cells clutter up the map significantly. This feature allows you to check a box marking a tower as a small cell.
This feature also adds an option to filter out small cells, with the default being to hide small cells.
This feature depends on your local web server (`Start-PointServer.ps1`) running, as it stores the list of small cells the local SQLite database.

![image](https://user-images.githubusercontent.com/98231591/150723518-f661c1fb-528e-4c36-9a52-ffb03f62d37f.png)
![image](https://user-images.githubusercontent.com/98231591/150723787-48df731c-30b2-459a-98c4-978813b0de5a.png)

## PCI Filtering ##
The existing PCI search is entirely useless, so this changes the PCI search box to filter the map to towers with a particular PCI.

This also adds a link on each sector to filter to matching PCIs. This is useful when T-Mobile adds a tower split and keeps the same PCI.

## Header Tools ##
Some very useful tools are hidden in places that take multiple tedious clicks to access. This brings them out where they're useful.

This also adds a `Refresh Towers` option.

![image](https://user-images.githubusercontent.com/98231591/150724288-dc21d473-4af9-46cc-a94d-695cec697dd8.png)

## Tower Locator Filter ##
When someone pins one tower incorrectly, they often pin others incorrectly.

This lets you filter towers to ones pinned by a particular user.

![image](https://user-images.githubusercontent.com/98231591/150724827-d23dd9cf-29e1-4d65-86b9-2f0f879734f3.png)

This also shows the user ID when you hover over a username link.

![image](https://user-images.githubusercontent.com/98231591/150724639-6ac21143-265c-4b57-aa96-1c95ea4d5b70.png)

Entering an exclamation mark (`!`) at the start of the filter box filters to towers pinned by other users.

You can include more than one user in the filter by separating user IDs with commas.
