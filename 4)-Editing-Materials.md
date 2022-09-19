## Exporting texture
Open any `.vtf` file until you find one you want to be colorable, then open it using VTFEdit, go to `File > Export` and make sure that Save as type is `.tga`

## Making the texture white
This is optional, but if your texture is not white, it won't look like the color the player is.<br>
On Photoshop, having the .tga open, select what you want to be white (or select nothing to make the entire image white), then go to `Layer > New Adjustment Layer > Black and White`. You can add a `Brightness/Contrast` layer if it's too dark.

## Making some parts colorable
If the entire texture should be colorable, you can skip this step.<br>
Go to the Channels tab, and if there's no Alpha channel, create it with the folded paper icon, then make it the only visible channel and paint it all black (unless it's the face texture and you notice shapes and stuff in white). Afterwards make the RGB channel visible and select what you want to be colorable, then paint that white on the alpha channel.

## Importing image
Using VTFEdit, go to `File > Import` and open the `.tga` file. If you made some parts not colorable, or the TGA already had an alpha layer that wasn't all white, make the Alpha Format be `DXT5`, otherwise make it `DXT1` to save on file size. I recommend making the Max Width and Max Height be 1024. Finally save it **(remember to save it as the same name at the same place it was before, VTFEdit will try to use the last export as the default name and that can make you override an old texture you were editing)**

## Making colorable
On the `.vmt` file, add these texts before the closing bracket. Depending on if the entire texture is colorable or only some parts are you'll have to add different text.

<table>
<tr>
<th>All Colorable</th>
<th>Some Parts Colorable</th>
</tr>
<td>

```
	"$blendtintbybasealpha" "0"
	"$blendtintcoloroverbase" "1"
	
	Proxies
	{
		PlayerColor
		{
			resultVar	$color2
			default		1 0 0
		}
	}
```

</td>
<td>

```
	"$blendtintbybasealpha" "1"
	"$blendtintcoloroverbase" "0"
    
	Proxies
	{
		PlayerColor
		{
			resultVar	$color2
			default		1 0 0
		}
	}
```

</td>
</table>

![Instructions](https://i.imgur.com/2nEapdC.png)