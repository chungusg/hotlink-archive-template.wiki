### (Re)name your files before uploading
It’s not possible to rename image/media files on Github’s web UI (it is possible with the local Git program). The "create-index" Action lists out the names of your files exactly, so you will end up with ugly strings of numbers and letters on your Index page if you don't rename them, which is terrible to look at and also plain old CONFUSING to navigate.

So if you're uploading on mobile or through Github on browser, name your files with easy to remember and distinctive filenames before you go ahead and upload them. This makes everything much easier, and it makes your Index page look nice :)

### My website isn’t updating when I edit my Github repository!

Check to see if your Pages is retrieving from the correct branch, and if it has automatic deployments enabled. 

![check settings](https://hotlink-archive-template.pages.dev/rename1/pages-branch.png)

<br/>

### Can’t see your Github repository when trying to link it on Cloudflare?

Check your Github applications Repository Access settings. Go to your ACCOUNT Settings > Integrations - Applications > Cloudflare > Repository Access

![cloudflare access setting](https://hotlink-archive-template.pages.dev/rename1/github-access.png)

<br/>

### Index action is failing!

Go back to step 3 in **Basic Setup** and check if you’ve given Actions permission to read and write.
If that’s not the issue, check to see if you’ve set up your "index.py" files correctly. The folder names should correspond to the parent folders, and the "create-index.py" file in the outer-most folder should have the correct folder names at the VERY BOTTOM.
<br/>

### How do I rename a folder (or move a file) in Github’s web UI?

It isn’t possible to directly rename a folder in Github’s web UI, doing it using Git on your computer is the most foolproof way to do it. But there is a way (except for media files). 

1. Go into the folder you want to rename and select a file such as “index.html” and enter the “edit” mode. 

2. Go to the file name and backspace until you can edit the parent folder name as well. This will create a new folder with the new name. 

You’ll have to do this to every file in the folder until they’re all in the new folder. 

Unfortunately, *you can’t do this with media files like png/jpg/etc*, because entering the “edit” mode on a photo “breaks” it somehow, and bye-bye image :’)
(Don’t worry if this happens, just don’t commit the change or roll it back in your history).

