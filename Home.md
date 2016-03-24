# Welcome to the Endless Sky Editor wiki!
This tool is used to edit Endless Sky's `map.txt` file.

##Opening and saving the map
Within `endless-sky-editor`, click File - Open (or press Ctrl/Command+O).

![File - Open Screenshot](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-1.PNG)

Navigate to `map.txt`, either from a local branch of the `endless-sky` repository or your Steam game folder. It is recommended that you work using a copy of the map file, rather than the original file. This should open to the full in-game map.

![Map Screenshot](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-2.PNG)

Clicking File - Save (or pressing Ctrl/Command+S) will present a dialog asking where to save the edited map.

##Galaxy Tab
Pan by clicking and dragging. Right clicking in the "Galaxy" tab allows you to place a system, presenting a dialog for the name. Systems can be moved around by clicking and dragging. Selecting a system and pressing Backspace will ask if you want to delete it.

![Dialog GIF](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-gif-1.gif)

Selecting a system and right clicking a different system will toggle a link between them.

![Deletion GIF](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-gif-2.gif)

##System Tab
Double clicking a system (or selecting a system and moving to the "System" tab) will reveal a sped-up view of the system and its planets. Entering the "System" menu in the top-left corner of the editor reveals various ways to edit the system's appearance.

![Menu Screenshot](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-4.PNG)

The system attribute pane on the left side of the editor allows you to change the system's name, government type, commodity prices, and fleet periods.

![System Pane Screenshot](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-5.PNG)

The fleet period value defines the minimum amount of time that must pass before a fleet of that type can arrive at that system.

##Planet Tab
Double clicking a planet (or selecting a planet and moving to the "Planet" tab) will show that planet's settings, including its name, attributes (used to define available jobs), photo, description, and available outfits/ships.

![Planet Settings](https://raw.githubusercontent.com/lehgogh/endless-sky-editor-wiki/master/ese-6.PNG)

Clicking the image allows you to change it. The "required reputation" field defines the minimum reputation required with the system's government to land. The "security" field is a 0-1 value that defines the chance of being scanned (and being fined for carrying illegal goods).

The "Attributes" determines what types of missions can occur there.
The "Outfitters" and "Shipyards" tabs decide what ships or outfits can be bought there.

A list of attributes can be found here:

A list of outfitters can be found here:

A list of shipyards can be found here:

##Images
When making a plugin, opening the map / saving the map in the folder .../YourPlugin/data/map.txt will allow for planets or landscapes in the correct places within the .../YourPlugin/images folder to be displayed.