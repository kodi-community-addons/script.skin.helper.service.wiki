### Tools and actions provided by the script
The script provides several tools and actions which you can use in your skin.

________________________________________________________________________________________________________

#### Music library search
```
RunScript(script.skin.helper.service,action=musicsearch)
```
This command will open the default search window for the music library. Might come in handy if you want to create a shortcut to music search from outside the music library window.

________________________________________________________________________________________________________


#### Video library search (extended)

```
RunScript(script.skin.helper.service,action=videosearch)
```

This command will open the special search window in the script. It has an onscreen keyboard to quickly search for movies, tvshows and episodes. You can customize the look and feel of this search dialog. To do that include the files script-skin_helper_service-CustomSearch.xml in your skin and skin it to your needs.

________________________________________________________________________________________________________


#### Special Info Dialog

```
RunScript(script.skin.helper.service,action=showinfo)
```
The script contains a workaround to use the DialogVideoInfo.xml from everywhere (e.g. from widgets). This special info dialog is also used by the Special search dialog (see above). As of Kodi Krypton (v17) this workaround is no longer needed as this functionality is available in Kodi natively.

________________________________________________________________________________________________________

#### Yes/No Dialog (dialogYesNo)

```
RunScript(script.skin.helper.service,action=dialogyesno,header[yourheadertext],message=[your message body],yesaction=[action for yes],noaction=[optional action for no])
```

This command will open Kodi's YesNo dialog with the text you supplied.
If the user presses YES, the action will be executed you supplied. To provide multiple actions, seperate by |
You can use any Kodi permitted action. If you also want to specify action(s when the user presses NO, also supplu the NOACTION argument.
________________________________________________________________________________________________________


#### Message Dialog (dialogOK)
```
RunScript(script.skin.helper.service,action=dialogok,header=[yourheadertext],message=[your message body])
```
This command will open Kodi's dialog OK window with the text you supplied
________________________________________________________________________________________________________


#### Message Dialog (textviewer)
```
RunScript(script.skin.helper.service,action=textviewer,header=[yourheadertext],message=[your message body])
```
This command will open Kodi's TextViewer window with the text you supplied.
________________________________________________________________________________________________________

#### Color Picker

Moved to seperate addon.

See: https://github.com/marcelveldt/script.skin.helper.colorpicker

For backwards compatability the colorpicker method can still be called on this main addon.
This behaviour might change in the future.


#### Youtube search
Shows a selectdialog with all searchresults found by the Youtube plugin, for example to search for trailers in DialogVideoInfo.xml.
The benefit of that is that user stays in the same window and is not moved away from the library to the youtube plugin.
You can supply a searchphrase to the script and optionally provide a label for the header in the DialogSelect.

```
RunScript(script.skin.helper.service,action=searchyoutube,title=[SEARCHPHRASE],header=[HEADER FOR THE DIALOGSELECT]
```

TIP: The results of the script displayed in DialogSelect.xml will have the label2 of the ListItem set to the description.

example 1: Search for trailers in DialogVideoInfo.xml
```xml
<control type="button">
	<label>YouTube $LOCALIZE[20410]</label>
	<onclick condition="System.HasAddon(plugin.video.youtube)">RunScript(script.skin.helper.service,action=searchyoutube,title=$INFO[ListItem.Title] Trailer,header=Search YouTube Trailers)</onclick>
	<onclick condition="!System.HasAddon(plugin.video.youtube)">ActivateWindow(Videos,plugin://plugin.video.youtube)</onclick>
	<visible>Container.Content(movies)</visible>
</control>
           
```
example 2: Search for artist videos in DialogAlbumInfo.xml

```
RunScript(script.skin.helper.service,action=searchyoutube,title=$INFO[ListItem.Artist], header=Videos for $INFO[ListItem.Artist]             
```
________________________________________________________________________________________________________



#### Busy spinner selector
Allows the user to select a busy spinner from some predefined ones in your skin. It supports both multiimage (folder with images and single image (.gif spinners. The user can provide his own texture(s or select from predefined spinners in the skin.

```
RunScript(script.skin.helper.service,action=busytexture             
```
The script fills this Skin Strings after selection: 
SkinHelper.SpinnerTexture.label --> the name of the selected busy texture
SkinHelper.SpinnerTexture.Path --> The full path of the selected busy texture

#####To provide busy spinners with your skin:
- Make sure to create a directory "busy_spinners" in your skin's extras folder.
- Inside that directory you can put subdirectories for multimage spinners or just gif files in the root.

Instead of supplying the busyspinners in your skin, the script can also use a Kodi image resource addon.

#####To use the busy texture
Make sure that you use a multiimage control in DialogBusy.xml. Example code:
```xml
<control type="multiimage">
	<width>150</width>
	<height>150</height>
	<aspectratio>keep</aspectratio>
	<imagepath>$INFO[Skin.String(SkinHelper.SpinnerTexture.Path)]</imagepath>
	<timeperimage>100</timeperimage>
	<colordiffuse>$INFO[Skin.String(SpinnerTextureColor)]</colordiffuse>
	<fadetime>0</fadetime>
	<visible>Skin.String(SkinHelper.SpinnerTexture.Path)</visible>
</control>
```

