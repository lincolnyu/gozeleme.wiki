# How to install and use Duplicate Files Finder

## Disclaimer

The software is for casual use only. It is a free software that hasn't undergone systematic testing and as a piece of software might contain defects that could lead to severe consequences including but not limited to data loss and hardware damage. The author is not responsible for any of these. So use with caution and always back up important data.

## How to install

Duplicate File Finder comes as a ClickOnce WPF application. So it works on most Windows desktop platforms with internet connection. The current version can be installed by clicking the ClickOnce Installer button on [the download page](https://gozleme.codeplex.com/releases/view/618430) and the installation will start automatically. 

As this is a free project and there's no ClickOnce certificate (which will cost the author a fortune) assigned to it, the installation may not pass the system's protection and be interrupted by security mechanism that prompts you to decide if you want to continue. Trust me the application just lacks a certificate and is genuine and as harmless as a glass of water and just give the installation a go to proceed. If you are on new Windows systems like Windows 10, the smart screen may prevent the installation and show a splash screen with only 'Don't Run' option. If you see this, simply click the 'more info' and then 'Run Anyway' to complete the installation.

## How to use

Once Installed, the application will automatically run or later on you can launch it from start menu.

#### Select folders

In the main window, click the '...' button to pick a folder or just type the folder path if you know it in the text box next to the button. Then clicking 'Add as included folder' will add it to the list below the button which contains directories to start the search from. Optionally you can add a folder path from the same text box by clicking 'Add as excluded folder' to the list that contains directories to be explicitly excluded from search. You can add multiple items to each of the lists. Select existing items and click 'Remove folder' will remove those folders from the lists. 

Alternatively you can directly drag folders to the main window and then they will appear in the text box, or directly into one of the two lists and they will appear in the list you drag them into.

### View Duplicated Files

Clicking 'Start searching' will initiate the search over all these folders and a second window that lists all the duplicate files will pop up.

The duplicate files found will be displayed as the search is in progress. You can pause the search by using 'Progress > Pause Search' menu item and resume it by clicking that item again. The search can be cancelled at any time by 'Progress > Stop' and once cancelled all the list will stop updating and remain showing duplicate files found so far. You can apply a filter on the list at any time from 'View > Filter'. Currently the filter filters out files with duplicates in less than the specified amount of data. The application is designed to update in a short while after any change is made in the filter dialog, however you need to move away from the text box by for instance pressing the 'Tab' key on the keyboard if you have changed the number to get the change entered.

!!!! Action on the Duplicated Files

If you have selected some files in a group or a few groups, then you can delete these files from the groups by using the 'Delete selected' button or the 'Action > Delete selected' menu item or the 'Delete' right click context menu item. The 'Undelete selected' button or the 'Action > Undelete selected' menu item or 'Undelete' context menu item undoes the deletion. 'Action > Delete unpicked' will do the opposite, deleting only unselected files. If you click 'Action > Pick representative' toggle item and the item is ticked, then it's in 'Pick representative' mode and then the items user click on in a group will be chosen as the representative and only one left in the group with all other items removed and replaced by a shortcut pointing to the representative. If you use 'Replace with shortcut' right click context menu command on selected items, the next click in a different file in the same group will designate that file as the shortcut target for those selected which will be replaced by shortcuts. 

All the above actions can be undone or redone by using 'Edit > Undo' or 'Edit > Redo' respectively.

*Note although the software is able to perform most of the above view changes and actions while the search is under way, it's recommended to do those after the search is complete or cancelled for best experience and reliability.*

The above actions are only marking the files in the application's memory and have no impact on the actual files until you click *'Edit > Apply'* to apply the changes, which is *NOT undoable*. So be careful.

!!!! Help

You can always press Help button or menu item to see this page.


!! How to uninstall

Though normally you don't need to, if you really want to remove it to save just a few kb of data, simply go to Programs and Features, find the application in the list and click uninstall, it will be removed as normal.
