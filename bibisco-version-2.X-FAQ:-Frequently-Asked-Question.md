#### 1) Are projects created with bibisco version 1 compatible with projects created with version 2?

No. Starting from version 2.0, bibisco is based on a completely different technology (node.js) compared to version 1.0 (java), so the projects created with version 1 of bibisco are not compatible with version 2. Then, if you are at the final chapters of your book on bibisco version 1, I suggest to finish it, and go to version 2 for a new project!

#### 2) Are projects created with bibisco Community Edition compatible with projects created with bibisco Supporters Edition?

Yes. They are fully compatible.

When launching the Bibisco Supporters Edition for the first time, you have simply to select the directory that was previously selected in the Community Edition as a project directory.

![welcome project directory](https://github.com/andreafeccomandi/bibisco/blob/master/images/welcome-project-directory.jpg)

You can read your actual project directory from the settings menu:
 
![settings page](https://github.com/andreafeccomandi/bibisco/blob/master/images/settings_button.jpg)

![start page](https://github.com/andreafeccomandi/bibisco/blob/master/images/settings_page.jpg)

#### 3) What are the differences between bibisco Community Edition and bibisco Supporters Edition?

The complete list of differences can be found on the [bibisco website](www.bibisco.com).

#### 4) How can I set dark mode?

Take a look at [this video](https://youtu.be/sqdFWhhBy2M).

#### 5) When I attempt to run bibisco on Windows, it does not start due to missing node.dll error.

"node.dll missing error" is a known problem related to windows operating systems and not to bibisco.

On the web there are many articles (just googling "node.dll missing error") that suggest how to try to solve the problem.

As you can understand, I can not take responsibility for suggesting one in particular.

bibisco's users are sharing the solutions found here [here](https://github.com/andreafeccomandi/bibisco/issues/171).

#### 6) When I run bibisco on Mac, bibisco crashes and report a read-only filesystem error.

![Error on Mac](https://github.com/andreafeccomandi/bibisco/blob/master/images/mac_readonly_filesystem_error.png)

This usually happens if you don't move bibisco.app to Application directory and you launch it from virtual volume (dmg file).

![Run bibisco inside dmg](https://github.com/andreafeccomandi/bibisco/blob/master/images/mac_launch_inside_dmg_archive.jpg)

To solve this you have to simply move the bibisco.app to Application directory using bibisco installer or the Finder (NOT the terminal).

This is due to App Translocation and these links should help you to better understand:

https://lapcatsoftware.com/articles/app-translocation.html

http://krypted.com/mac-security/app-translocation-services-os-x-10-12/

#### 7) On Ubuntu 18.04 bibisco 2 not start. After downloading I extracted the files and tried to start the Bibisco executable: nothing happens. 

Linux 18.04 LTS missing a library needed by bibisco: `libgconf2-4`.

So, to run bibisco on Linux 18.04 LTS you have to install this library; from the terminal, you have to launch this command:

`sudo apt -y install libgconf2-4`

#### 8) I've downloaded bibisco Supporters Edition on my PC/Mac. How can I download it again? How can I download it on another PC/Mac? 

After buying bibisco, you should have received an email like this (if you can't find it check the spam folder):

![email purchase](https://github.com/andreafeccomandi/bibisco/blob/master/images/email-purchase.png)

Now, you have to press the button View Product; the button takes you to a page where you can download again the application:

![download page](https://github.com/andreafeccomandi/bibisco/blob/master/images/download-page.png)

#### 9) How can I save projects on a cloud drive, DropBox or Google Drive for example?

To save your projects on a cloud drive, Dropbox or Google Drive for example, you simply have to choose as bibisco projects directory, a directory on your PC or Mac that is synchronized with Dropbox or Google Drive.

You choose the bibisco projects directory when you first launch bibisco and you can change it from the settings menu.
 
![settings page](https://github.com/andreafeccomandi/bibisco/blob/master/images/settings_button.jpg)

![start page](https://github.com/andreafeccomandi/bibisco/blob/master/images/settings_page.jpg)

#### 10) My projects seem to have disappeared. What can I do?

First of all, let's see how bibisco organizes the projects.

All projects are saved in the bibisco projects directory; you choose the bibisco projects directory when you first launch bibisco and you can change it from the settings menu.

The projects directory has this structure:

![bibisco folder structure](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-folder-structure.png)

* **projects directory** (purple arrow): is the projects directory you choose.
* **\_internal_bibisco2_projects_db\_** (green arrow) is the parent directory of all projects.
* **backup** (red arrow): is a backup directory where, _every time bibisco starts_, every project is exported as archive (file with extension .bibisco2). Each archive file has a significant name: _title of the project_ (red line) _ _identifier of the project_ (blue line) _ _timestamp of backup_ in the form YEAR_MONTH_DAY_HOURS_MINUTES_SECONDS (green line).

![bibisco backup folder structure](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-backup-folder-structure.jpg)

* **other directories** (blue arrow): specific project directory that contains a JSON file (red arrow) that is the project file and images directory (blue arrow) that contains the images of the project.

![bibisco project folder structure](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-project-folder-structure.png)

To restore the work, if the project directory is present on the computer:

1.  Verify in the _Settings_ -> _Directory of the projects_ that the directory is correct: it has to be the projects directory (the directory indicated with the purple arrow in the previous image).

![bibisco home settings](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-home-settings.png)
![bibisco settings](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-settings.png)

2. If the pointing is correct and the projects still do not appear in the list of projects, import them individually as archive, selecting them from the backup directory.

![bibisco home import project](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-home-import-project.png)
![bibisco import project](https://github.com/andreafeccomandi/bibisco/blob/master/images/bibisco-import-project.png)

If the projects directory is not present in the computer and you have a backup archive file (.bibisco2) you can import it as indicated in the previous point 2).

Ok, but why did it happen? Bearing in mind that the bibisco **never** deletes the project directory, the most common causes are:
1. The bibisco projects directory has been moved.
2. The bibisco projects directory has been renamed.
3. A new version of the bibisco has been downloaded to the computer and the bibisco projects directory has not been configured correctly.
