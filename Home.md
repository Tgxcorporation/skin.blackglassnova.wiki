# Black Glass Nova skin for Kodi
This wiki is intended as a collection of faqs.

## Main Menu Editor

The main menu editor is based on the [script.skinshortcuts](http://kodi.wiki/view/Add-on:Skin_Shortcuts) addon.
You can find it Settings -> Skin Settings -> Home -> Customize menu items and widgets.

![](http://i.imgur.com/b4O0ye4.jpg)

It may seems a little overwhelming at first, but it's indeed rather simple.

### New Basic Item
Let's make an example with the Youtube addon (you have to install it from the add-on browser):

- Click on "Add" to add a new item in the home menu. You can see a new item with Label set to "None", Action set to "Noop" and background and thumbnail set to "Default". This item is empty and will not produce anything in the home menu if you leave it like this.
- Let's make the item call the Youtube addon. Click the "Choose shortcut" button -> Select the "Add-on" item in the list -> Select the YouTube entry in the list -> Select the first entry in the list "Create shortcut to here".
- Now the custom home item has changed Label, icon with the Youtube logo, and action with "ActivateWindow(......)". You do not need nothing more.
- Exit the Home Menu editor by pressing "Esc" or "Back" on the remote.
- Exit Skin settings by pressing "Esc" or "Back" on the remote.
- You should see at the top a progress dialog telling that Kodi is building the menu.
- Exit the Settings screen and you should be in the home menu and see a working Youtube icon as the last item in the menu.

That's all for a basic configuration.

### Advanced Custom Item
You can now customize the Youtube shortcut deeper. This is optional:

- Return in the home menu editor and scroll the home menu to the youtube item you created before.
- Let's move the item to be the first in the home menu list. Just press the "Left" button till the item is the first of the list.
- You can rename the item. Just press "Set label". With the keyboard screen edit the name to for example "My videos on Youtube". Press "Done".
- Now you can change the icon. Press the "Set thumbnail" button. Browse to the picture you like and click on it. You can see the icon has changed to your picture.
- Change the background. Press the "Select background" button. Select "Single Image" and browse to the picture you like and click on it. You can see the background has changed to your picture.
- You can add a submenu adding a smart playlist created before. Press the "Customize Submenu" button. The list is empty. There's only an entry called "None" ready to be edited. Again click on the "Choose shortcut" button -> "Video Library" -> "Playlists" -> Select the name of your Playlist -> Do you want do "Play" or "Display"? Select "Display". You have now a working submenu item called "PlayLists". We can edit the name with the "Set label button". You can add new items as well in the same way.
- Press "esc" when done and return the the main menu editor.
- Exit the Home Menu editor by pressing "Esc" or "Back" on the remote.
- Exit Skin settings by pressing "Esc" or "Back" on the remote.
- You should see at the top a progress dialog telling that Kodi is building the shortcuts.
- Exit the Settings screen.
- You have the firt item in the home menu called "My Videos on Youtube" with a customized icon and background and a submenu with one item. If you click on the submenu item, you will see your smart playlist.
