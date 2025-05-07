
### Perform site customization/advanced setup with Github Desktop on your PC
Github’s web UI is great, but it has major limitations. I highly recommend that you use Github Desktop during the initial setup, as well as when you want to make major organizational changes to your files/site. Once you have everything set, though, you can use Github in your browser to upload whatever files you want to hotlink at the moment.

- **Download Github Desktop and “clone” (download a copy of) the repository you made.**
- This is the best time to rename/rearrange folders + files, etc.
	- There are other methods in the **Troubleshooting** section if you need, but Github Desktop is by far the easiest way
	- see **Adding/Renaming Folders** for important info on how to properly rename/add folders
	- see **About the Index Page** for how to customize your Index pages
- Once you’re done editing, “push” (upload) all the changes you made to your online Github repository.

Having some sort of text editor like Notepad++ is useful for editing any code, the automatic color-coding is very helpful. You can edit in plain old Notepad as well, it just won’t look as nice.

### About the Index Page
The template repository uses a python Action to automatically create an HTML "home" page with an Index of ALL the files in the folder every time it is updated. 

This is particularly convenient for mobile use, as you can upload a file, and the python action automatically updates the Index page.

- If you don’t want this, just disable the “create-index” Action and delete the .py files. You can just type in the file locations to get to each file, or you can manually maintain an home/Index page yourself, which isn't hard if you know some basic HTML and can remember to do it consistently.
- Also note that if you wish to change any of the content on your Index pages, you must edit the "index.py" file, not the "index.html" file. The "index.html" file gets re-written every time the "create-index" Action is run in order to keep the file index up to date.

### Adding/Renaming/Deleting Folders
> **Disclaimer:** This is a bit convoluted because I am extremely unqualified to be working with python OR HTML. There’s probably an easy way to do this, but I don’t have the skill to do it, and most of the stuff here is copied from stuff I found around. If you know a better way to do things, please let me know, it’d make my life easier too!

Adding or renaming folders involves some extra steps. 

**1. The "index.py" file inside the folder needs to be edited to match the parent folder name.**

The place you need to do this is found near the top of the file (highlighted below)

![where to change folder name](https://hotlink-archive-template.pages.dev/change-index-folder.png)


**2. Then the outer-most "create-index.py" file needs to be updated to match the new name as well. If you’ve added a new folder, duplicate and adjust the code to match.** 

The place you need to do this is found at the bottom (highlighted below)

![where to edit](https://hotlink-archive-template.pages.dev/create-index.png)

- If you don’t need any folders at all, great! Just delete them and their contents! No need to edit any files. (Don’t delete “index.html” or “create-index.py” or “.github/workflows”!)
- If you would like to have these folders for later use, leave them as-is and simply edit the index files.
	- The relevant lines of code at the bottom of "create-index.py" like in the previous step for renaming folders. You may delete this code, or comment it out (using # at the beginning of a line will make it “invisible” to the computer)
 	- Then, add the folder’s name to the “exclusions” list at the top of the "create-index.py" file so that it doesn’t show up on your Index page (highlighted below)

![enter the folder you want to exclude](https://hotlink-archive-template.pages.dev/rename1/index-exclude.png)

<br/>

- You can also use this same concept to create "invisible" files/folders. Any files/folders included in the "exclusions" list in "(create-)index.py" will not be listed on the Index page, however they can still be found through the direct URL to the file.
	- On the flipside, this means simply hiding the file/folder from the Index page does not get rid of the file from your site. Anyone who has the URL will be able to find that file unless you remove it, or move its location to change the URL
