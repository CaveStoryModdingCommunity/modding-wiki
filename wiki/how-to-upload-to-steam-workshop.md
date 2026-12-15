
# Uploading mods to the Steam Workshop
    
Taken from: [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3853511155).

This is a guide on how to upload mods to the Steam Workshop for Cave Story+ (2026) by [Dr. Ragtime](https://steamcommunity.com/id/MrRagtime).

### Getting started

<img width="50%" alt="workshop-frontpage" src="/wiki/img/tutorials/workshop/workshop-frontpage.png" />

First, you should already have a mod ready to upload by this point.
Make sure Cave Story+ is up to date and launch the "Play Workshop Uploader" option.

<img width="50%" alt="steamlaunch-options" src="/wiki/img/tutorials//workshop/steamlaunch-options.png" />

Next, you're going to want a `metadata.xml` in order to choose a mod.

Download this template:
- <a href="/files/SteamWorkshopXMLTemplate.xml" download>metadata.xml</a>

If you can't download that than here is an example:

```
<?xml version="1.0" encoding="UTF-8"?>
<metadata>
    <name>MODNAME</name>
    <directory>isnt_used</directory>
    <id>0</id>
    <description>TEST</description>
    <version>1.0</version>
    <visibility>Private</visibility>
    <tag id="Insert-Tag"/>
</metadata>
```

### Setting up the mod Edit

Make a folder and Inside of that folder, have a `icon.jpg` and a 'content' folder. Make sure to rename the `SteamWorkshopXMLTemplate.xml`, to `metadata.xml`. Place the `metadata.xml` in that content folder. The content folder acts like the `data` folder in Cave Story+. Your `Expansion`, `Music`, `Graphic`, `Face.1.png`, & etc folder/files go here along side that `metadata.xml` file.
Files here will overwrite the base game so keep that in mind. If you want to just tell the mod to pull from the base game instead, then put a pink overlay over the image like this:

`Face.1.png` example. RGB HEX Value=#FAAFFA

<img width="50%" alt="pinklayer-example" src="/wiki/img/tutorials/workshop/pinklayer-example.png" />

Your folder should look something along the lines of this:

<img width="50%" alt="mod-contentfolder-example" src="/wiki/img/tutorials/workshop/mod-contentfolder-example.png" />

Now back in the "Mod Uploader". Go to "Choose Mod..." and open the `metadata.xml`.
You can modify the xml before hand to give your mod a name, description, etc but you can always do that after uploading it (Recommend to upload as Private first).
Leave "id" as 0 since leaving at 0 after publishing will make Steam generate an id for you upon upload.

Your icon must be a 512x512 jpg image.

<img width="50%" alt="addonicon-example" src="/wiki/img/tutorials/workshop/addonicon-example.png" />

Here you can set your tag(s), description, and changelog notes.

### Publishing your addon

Click on the "Upload Mod" button to upload it to the Workshop. This will also generate your mod's ID.
To find your addon's page, go to your profile, scroll down until you see the "Workshop Items" button on the right. Click on that. It should bring you to a page like this:

<img width="50%" alt="addon-onthe-workshop" src="/wiki/img/tutorials/workshop/addon-onthe-workshop.png" />

Next click on your addon to open it's page.
You will see the "OWNER CONTROLS" area where you can Edit title & the description of your addon, and change the visibility to be Public or etc.

<img width="30%" alt="owner-controls" src="/wiki/img/tutorials/workshop/owner-controls.png" />

### Subscribing to your addon

When you subscribe to your addon [+], the mod will automatically be applied to the game when it opens again. You can unsubscribe to it either through the Steam Workshop, through the Properties for the game through the Steam Library, or through the "Mod Manager".

<p align="center">
  <img src="/wiki/img/tutorials/workshop/workshop-items-example.png" width="33%" alt="List of Workshop items">
  <img src="/wiki/img/tutorials/workshop/enabled-addons-example.png" width="33%" alt="Enabled addons">
  <br>
  <img src="/wiki/img/tutorials/workshop/modmanager.png" width="50%" alt="Mod Manager">
</p>

### Conclusion
Congratulations!! You just have uploaded your mod to the Steam Workshop.
If you have questions or anything, you can ask the author of this guide on Discord (`@mrragtime`) or on the CSMC server (listed in [Helpful Links](/#helpful-links)).
