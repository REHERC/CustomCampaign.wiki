# 1 - Creating a campaign
## 1 A - Installing the editor tool
Download the campaign editor (download it from [here](https://github.com/REHERC/CustomCampaign/releases/latest)).

Then open the executable file (windows only, sorry for mac/linux users).
You can find the editor under `{PLUGIN DIRECTORY}\Data\Campaign Editor.exe`

## 1 B - Creating the campaign
In this first part, we're going to see how to modify the campaign informations like name, description, levels, etc ...

### 1 B.0 - The editor tool
The software should look something like this when opened:

![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Editor%2001.png?raw=true)

The editor is divided in two major parts: the settings tab and the levels tab.

### 1 B.1 - The settings tab
The settings tab allows you to modify basic campaign infos:
- **Campaign name**<br>
The name of the campaign displayed in the game.
- **Campaign description**<br>
The description of the campaign (keep it short as the text can get hidden if it gets too big).
- **Campaign logo**<br>
The path to a png file representing the campaign logo.<br>
**NOTE:** the path must be relative to your pak file and can include sub directories (saved campaign file).
- **Authors**<br>
List of everyone who was involved in the creation of the campaign.<br>
**NOTE:** To add multiple authors, separate their names using a semi-column `;`.

<br>

Example:<br>
![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Editor%2004.png?raw=true)

### 1 B.2 - The levels tab (1/2)
Having a campaign with a name and a description is fine but adding levels to it is better.

Once in the <u>levels tab</u>, right-click in the list and click **Add**.
![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Editor%2005.png?raw=true)

You should see a new window appear called "*Custom Campaign SDK - Add a level*".

### 1 B.3 - Adding a level
![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Add%20level%2001.PNG?raw=true)

The levels window is used to add a level to the campaign playlist (be careful: the game doesn't allow duplicates).
- **Level file**<br>
The path to the level file.<br>
**NOTE:** the path must be relative to your pak file and can include sub directories (saved campaign file) and end with the file extension `.bytes` (otherwise, the **OK** button will be grayed out).
- **Level name**<br>
The level name displayed when the level starts.
- **Level sector name**<br>
The sector name displayed when the level starts (Example: `- SECTOR 17 -`).<br>
**NOTE:** you can write anything here. you're not limited to sector names !
- **Loading background**<br>
The background used when loading the level (Like for *Lost to Echoes* levels).<br>
**NOTE:** you can leave this field blank to use the default backgrounds.

<br>

Example:<br>
![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Add%20level%2002.PNG?raw=true)

### 1 B.4 - The levels tab (2/2)

Once you have added multiple levels, you can <u>reorganize entries</u> by clicking and dragging an item on top of another (you should see a line where the item will be moved).

You can <u>edit a level entry</u> at any moment by right-clicking on an item and then select **Edit** or by double-clicking on an item. From there you can follow the steps described in **[1 B.3 - Adding a level](https://github.com/REHERC/CustomCampaign/wiki/Campaign-editor#1-b3---adding-a-level)**

You can <u>remove a level entry</u> by right-clicking on an item and then select **Remove**.<br>
This action can't be undone (unless you re-open the file without saving but you will lose any unsaved changes)
**NOTE:** This action won't erase any file on your disk and will only remove the item from the level playlist.<br>

Example:<br>
![Campaign editor](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Editor%2006.png?raw=true)

# 2 - Exporting the campaign

In this second part, we're going to see how to package everything needed for the campaign to work into a zip file (easy to share).

## 2 A - Opening the packager and exporting as a zip archive

To open the packager window, click on **Pack files** in the toolbar.<br>
![Pack files](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Pack%20files.png?raw=true)<br>
You will then be prompted to open a pak file. If you want to pack the campaign you're editing make sure you save the file before you re-open it in the packager.

After selecting your pak file, the packager window should open and search for errors (missing files).<br>
![Campaign packager](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Packager%2001.PNG?raw=true)

If you don't see any line hilighted in red. That means you can click on **Export as ZIP file** and save your campaign to your disk.

If files are missing, refer to **[2 B - Missing files](https://github.com/REHERC/CustomCampaign/wiki/Campaign-editor##2-b---missing-files)**

## 2 B - Missing files

If the packager window indicates missing files when exporting, that means that either you saved your pak file in the wrong directory or you haven't included the files in its directory.

Example:<br>
![Campaign packager](https://github.com/REHERC/CustomCampaign/blob/master/Wiki/Images/Packager%2002.PNG?raw=true)

How to fix it:

In this example, the `Images/Campaign.png` file is missing.

Let's say your pak file is saved in `C:\Campaigns\Campaign.pak`.<br>
Then the folder structure should look like that:

```plaintext
C:/
| Campaigns/
  | Campaign.pak (your pak file)
  | Images/
    | Campaign.png (the missing file)
    | Loading.01.png
    | Loading.02.png
  | Levels/
    | 01.bytes
    | 01.bytes.png
    | 02.bytes
    | 02.bytes.png
```

Using this representation of the folder structure, you can see that the `Campaign.png` file should be placed under `C:\Campaigns\Images`.

When you are done, click **Refresh** to update the list.
