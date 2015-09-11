Upon launching the application, the user is greeted with the following screen:
![](http://imgur.com/GbXVg3V.png)

To import a Keymap file, select "File > Import" and select the desired keymap file from the Planck directory inside the TMK project.
![](http://imgur.com/Ch5lQiu.png)

The user will then see an import success/failure message.
![](http://imgur.com/ltv7N9B.png)

To edit a layer, select the desired layer through the Select Layer menu. Once a layer is selected, a grid of "Keys" will be populated with their functions displayed.
![](http://imgur.com/N593bHv.png)

Keys may be edited by clicking on them and using the Keymap section to the right of the screen.
![](http://imgur.com/vcgWTcj.png)

### Keymap Type
Each key can be of three different types: Keypress, Momentary Layer, and Set Layer. A Momentary Layer key will temporarily change the layer to the selected Reference Layer. An example of this is the Raise and Lower buttons, where holding down the button temporarily changes to the "Raise" or "Lower" Reference Layer. A Set Layer will permanently change the current layer. An example of this is the ability to switch from Qwerty to Colemak in the Planck's default layout. Everything else is considered a Keypress.

### Editing the Keypress
A Keypress can be set by one of two ways. The desired key can be selected from the Key Press drop down, or if the keymap file code for the keypress is known, it can be manually entered by selecting the "Manual Function" checkbox and entered the code into the "Keymap Function" textbox.

### Editing Momentary and Set Layers
Upon selecting the Momentary or Set Layer Keymap Types, the Key Press selection will be disabled and the Reference Layer selection will be enabled. The user can then set which layer will set by the pressing the selected key.
For example: if the user wishes to set the Raise button, they would select the button they wish to set, set Type to Momentary Layer, and select RAISE from the Reference Layer drop down. When adding a layer button, the Keymap Function will automatically be populated. There should be no reason to edit it.


## Layers

Layer names are populated from their corresponding comment inside the keymap file, which is also written when saved.

### Adding a Layer
A new layer can be added by selecting Edit > Add New Layer

### Deleting a Layer
To delete a layer, select the layer you wish to delete from the Select Layer menu, then select Edit > Delete Current Layer.

### Renaming a Layer
To rename a layer, select the layer you wish to rename from the Select Layer menu, then select Edit > Rename Current Layer and enter the new name of the layer.


## Saving

After you have finished making your changes, you can save the file by selecting File > Save. Currently you can only save the file that has been opened and the original file will be overwritten. Because of this, it is recommended to always make a copy of the original file before editing/saving in case something goes wrong.