# For Better, For Verse

## Setup

* Install the GitHub client for your particular operating system ([Windows](https://windows.github.com/) or [OS X](https://mac.github.com/)) - for revision control.
* Install [oXygen](http://www.oxygenxml.com/) - for editing TEI.

### Getting the Files (first time only)

Go to https://github.com/waynegraham/for_better_for_verse and on the right-hand side of the screen, click the "Clone in Desktop" button. This will launch the GitHub client and ask you where you want to clone the project.

![](http://i.imgur.com/bXJQRNJ.png)

## Workflow

Always start by clicking the Sync button in the GitHub client.

![](http://i.imgur.com/JTWfrCd.png)

### New Poem

You may of course start from scratch to enter all the TEI code, verse text, and everything.  But the following shortcut has been found attractive by those who have gone before you.

Open the directory that has the copy of the files from GitHub (e.g. `Desktop\for_better_for_verse\poems`) and make a copy of a poem. Rename the poem file in the format:

    LastName - Title.xml

Open this file in oXygen and edit with the new poem.

### Existing Poem
Open the file you wish to edit in oXygen and make the necessary changes.

## Committing Changes

When you are satisfied your poem is sufficiently encoded, open the GitHub client. In the middle panel, you will see "Uncommitted changes" and on the right, what actually changed in the file. 

![](http://i.imgur.com/kvPlV5c.png)

Add a brief summary (e.g. Fixed missing foot tag) in the **Summary** and provide a more detailed explanation should you choose. When you're satisfied, click on the "Commit to master" button. It's a good practice to commit each of these poems individually.

## "Pushing" to GitHub

You can make as many local commits as you like, but until you click on the **Sync** button in the GitHub client, these files will not go to the server. It is a good practice to click on this button a lot (even if you haven't made changes).

## Quandu Bridge

After the files are at GitHub (you can verify by finding it at https://github.com/waynegraham/for_better_for_verse/tree/master/poems), you need to tell the servers to **pull** these updates.

* Log on to the Quandu Bridge application
* Click on the project (prosody)
* Click on the "Production" tab
![](http://i.imgur.com/qNEFYfy.png)
* Click on "deploy:update_poems"
* When finished, the status on the page will change to "complete"

![](http://i.imgur.com/cI5aBLj.png)

## Wordpress (for new poems)
* Log on to Wordpress and add a new post. 
* Add the poem's title
* Add an "**application**" custom field with a value of

    http://prosody.lib.virginia.edu:8080/prosody/exercise.jsp?poem=poem_file_name.xml

* Add another field for "**author**" with the Author's name as you want it displayed in the navigation panel.
![](http://i.imgur.com/LvMe7JI.png)
* Click the **Preview** button to test everything out.
![](http://i.imgur.com/SMxVk5V.png)

After this works, you can click the categories to make sure everything displays where it should.

### Things that can go wrong:

You'll see a scary web page in the application box (where the poem text should have appeared) if something has gone wrong. Some things to check:

* The file name in the application is correct (spaces, capitalization, and has '.xml' at the end).
* The domain name is incorrect (e.g. http://staging.prosody.lib.virginia.edu vs http://prosody.lib.virginia.edu). It should always be **http://prosody.lib.virginia.edu**
* The TEI file has an error.
* Try looking at the generated **application** page (e.g. http://staging.prosody.lib.virginia.edu:8080/prosody/exercise.jsp?poem=Tennyson - Enoch Arden.xml).

## Publishing

Until you click on the **Publish** button, only those who are authorized by Wordpress will see the poems. You can also "unpublish" a poem by setting the visibility to "Private" in the publish settings.

![](http://i.imgur.com/9XqEaou.png)