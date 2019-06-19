## Using System Preferences

You can assign your own keyboard shortcuts to any menu item using: 

System Preferences > Keyboard > Shortcuts

- Here I am choosing to use <kbd>Cmd</kbd>+<kbd>K</kbd> to insert a Link in the current note:

  ![Untitled](https://user-images.githubusercontent.com/49612/58702279-43ac9a00-839d-11e9-8d51-14aaf709cb0f.png)

- which shows as:

  ![Screen shot 2019-05-31 at 12 11 15](https://user-images.githubusercontent.com/49612/58702285-460ef400-839d-11e9-9f58-6566f8425a75.png)

- and in FSNotes:

  ![Screen shot 2019-05-31 at 12 11 32](https://user-images.githubusercontent.com/49612/58702288-4909e480-839d-11e9-89e6-d5f84d9229d4.png)

## Using Terminal

If you want to use <kbd>Cmd</kbd>+<kbd>Delete</kbd> for "delete text to beginning of line" you can change the "delete note" hotkey to <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Delete</kbd>. This can be done in Terminal as follows:

`defaults write co.fluder.FSNotes NSUserKeyEquivalents -dict-add 'Delete' '@$\U0008';`