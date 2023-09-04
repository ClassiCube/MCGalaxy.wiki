Using custom textures in MCGalaxy.

# Prerequisites
A program capable of editing .png images and saving WITH TRANSPARENCY (So, no default MS Paint allowed!!!)
Here are two free programs that are recommended:
- Paint.net ( https://www.getpaint.net/ ) (Windows)
- Gimp ( https://www.gimp.org/ ) (Multi-platform)

# Step one: get a texture pack template
### If the server already has a texture pack
- Download the texture pack from the map you're currently in using `/mi env`
### If the server has no texture pack or you want to start from default
- Make a copy of `default.zip` from the `texpacks` folder next to your `ClassiCube.exe`.

# Step two: editing the texture pack
Go inside the zip file, locate the file you want to edit (e.g. terrain.png), copy that file, and paste it outside of the .zip file.

In most cases, you want to change or add new block textures. The file for this is named terrain.png. Now that you have terrain.png outside the zip file, you can edit it. Open it in your program of choice and have at it.

If you are editing an existing server's texture pack, it may be useful to put new textures at the bottom right to avoid conflicting with possible future textures the server owner decides to add.

After you're done editing the file, don't forget to copy it back into the .zip file. You can do this by clicking and dragging the file into the .zip.
    
# Step three: upload your texture pack online
https://garbage.loan/ is a service dedicated to hosting ClassiCube assets, so we'll use it for this tutorial.

Dropbox is also an option, provided your server and players are up-to-date.

To use https://garbage.loan/, just log in with ClassiCube, upload your file, then click the `Copy link` button!
# Step four: apply the textures
### If you are applying it to your /os realm
Use `/os map texture [url of .zip file]`

You can use ctrl + v to paste the url into your chat bar if you still have it copied from step three.
### If you are the server owner
- Apply the textures to every level using `/texture global [url of .zip file]`
- Apply the textures to a single level using `/texture level [url of .zip file]`
    
# Step five: now what?
Now that you have custom textures, you might want to add a new block using them. Please refer to the [custom block creation field guide](https://www.classicube.net/forum/viewpost/b_a/)