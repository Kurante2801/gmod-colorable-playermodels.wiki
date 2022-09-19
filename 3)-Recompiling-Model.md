
## Setting up Crowbar
First we need to tell Crowbar where your Steam library is located.<br>
At the bottom of the "Set Up Games" tab change the path of <library1> (unless it's already correct).<br>

In this example, `<library1>` is on D because my Steam library is on an external drive, but if you're not using multiple drives and Steam is installed on the default path `<library1>` should look like `<library2>` does.<br>
![Instructions](https://i.imgur.com/dCpzQIo.png)

## Decompiling the model
Go to the "Decompile" tab and browse for the model's .mdl file, using the example model the file is located at `models\kemono_friends\raccoon\raccoon_player.mdl`, change the output to be subfolder and finally press the Decompile button and wait until it's done.<br>

## Compiling the model
Afterwards open the `.qc` file inside the decompiled folder, change the `$ModelName` to be different, I will be using `kemono_friends/raccoon/raccoon_player_colorable.mdl`.<br>
In the same qc file also change the `$CDMaterials` (you'll probably have to search with CTRL+F), I will be using `models\kemono_friends\raccoon_colorable\`. Then press the Compile button.<br>
Finally mode the `models` folder you compiled into the addon's root folder (where the original models folder is).<br>

**If the player model has custom hands/arms you'll need to do the same steps but with the hands model file**

### Troubleshooting
> unknown controller =

This error happens because there are spaces in the names, you can fix this with Notepadd++ using regular expressions.<br>
You can find `%(.+) = (.+)` and replace with `"%$1" = "$2"` and make sure to set Search Mode to Regular extension
![Regex Instructions](https://i.imgur.com/FyL4Ubb.png)

## Moving materials
On the .QC file you specified where the model's materials are located, you need to move them from where they were to where you specified.<br>
Additionally you need to edit all `.vmt` files' `$basetexture` property to match the new path. Using Notepad++ you can use Replace in Files, located on the search menu under the Replace tab (set Search Mode to Normal). **Make sure you search for both forward backspace `/` and backwards backspace `\` since some textures use both at the same time**<br>
![Replace all Instructions](https://i.imgur.com/qgoPwy8.png)
