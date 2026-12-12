
# Uploading mods to the Steam Workshop
    
Taken from https://steamcommunity.com/sharedfiles/filedetails/?id=3853511155

This is a guide on how to upload mods to the Steam Workshop for Cave Story+ (2026) by [Dr. Ragtime](https://steamcommunity.com/id/MrRagtime).

### Getting started
<img width="1358" height="720" alt="banner" src="https://github.com/user-attachments/assets/e509bb92-5b4d-4770-aa89-6cfce4764c2f" />
First, you should already have a mod ready to upload by this point.
Make sure Cave Story+ is up to date and launch the 'Play Workshop Uploader' option.

|

<img width="514" height="446" alt="Untitled" src="https://github.com/user-attachments/assets/c52e0131-260f-4286-aa2d-324e322d3589" />



Next, you're going to want a metadata.xml in order to choose a mod.


Download this template:
- https://drive.google.com/file/d/1bm8uPu-ylpPnhRy6Q8-vr_TPkxs7_rkL/view?usp=sharing
If you can't download that than here is an example:
|
<img width="364" height="214" alt="x" src="https://github.com/user-attachments/assets/31921e68-aa40-4278-acfb-47853f819e95" />

|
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
Make a folder and Inside of that folder, have a `icon.jpg` and a 'content' folder. Place the 'metadata.xml' in that content folder. The content folder acts like the 'data' folder in Cave Story+. Your 'Expansion', 'Music', 'Graphic', Face.1.png, & etc folder/files go here along side that metadata.xml file.
Files here will overwrite the base game so keep that in mind. If you want to just tell the mod to pull from the base game instead, then put a pink overlay over the image like this:
Face.1.png example. RGB HEX Value=#FAAFFA

<img width="622" height="524" alt="Face 1" src="https://github.com/user-attachments/assets/c4b9da82-6cf9-42d1-a9a9-11ea583211ee" />

Your folder should look something along the lines of this:

<img width="700" height="234" alt="ex" src="https://github.com/user-attachments/assets/6b4a36cc-706c-4c4a-8148-8cad1e300851" />

Now back in the Mod Uploader. Go to 'Choose Mod...' and open the metadata.xml.
You can modify the xml before hand to give your mod a name, description, etc but you can always do that after uploading it (Recommend to upload as Private first).
Leave 'id' as 0 since leaving at 0 after publishing will make Steam generate an id for you upon upload.

Your icon must be a 512x512 jpg image.

<img width="1256" height="494" alt="ima" src="https://github.com/user-attachments/assets/2fc3dd21-6b8b-46c6-bfdb-ea5257af0610" />

Here you can set your tag(s), description, and changelog notes.

### Publishing your addon
Click on the 'Upload Mod' button to upload it to the Workshop. This will also generate your mod's ID.
To find your addon's page, go to your profile, scroll down until you see the 'Workshop Items' button on the right. Click on that. It should bring you to a page like this:

<img width="1000" height="504" alt="exa" src="https://github.com/user-attachments/assets/8ec37ddb-ada1-4791-9325-fa8d1925a037" />

Next click on your addon to open it's page.
You will see the 'OWNER CONTROLS' area where you can Edit title & the description of your addon, and change the visibility to be Public or etc.

<img width="296" height="400" alt="o" src="https://github.com/user-attachments/assets/ba34194f-3967-4ab2-bd43-e70e33a87a6d" />

### Subscribing to your addon
When you subscribe to your addon [+], the mod will automatically be applied to the game when it opens again. You can unsubscribe to it either through the Steam Workshop, through the Properties for the game through the Steam Library, or through the Mod Manager.

<p align="center">
  <img src="https://github.com/user-attachments/assets/22e038ed-6f08-4a7e-b6e0-751f1b3ed0fe" width="49%" alt="workshop">
  <img src="https://github.com/user-attachments/assets/f82cb696-c0fa-4864-bb47-b57ba89073c3" width="49%" alt="menu">
  <br>
  <img src="https://github.com/user-attachments/assets/93083ac9-9206-4b2d-8aa4-aeeb863d89e0" width="49%" alt="manager">
</p>

### Conclusion
Congratulations!! You just have uploaded your mod to the Steam Workshop.
If you have questions or anything, please let me know. Comments are open.

#### Contact:
Discord
- @MrRagtime<sub>[discord.com]</sub>
Steam
- https://steamcommunity.com/id/MrRagtime
