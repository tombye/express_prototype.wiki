This tutorial will introduce you to using the Terminal program by looking at how you already use a lot of them through the OSX Graphical User Interace (GUI).

Terminal is a program that lets you do things on your Mac without using the OSX GUI.

## Opening Terminal

You can open the Terminal program through **Spotlight** or by opening a **Finder** window and clicking on **Applications** in its sidebar, then going to the **Utilities** folder inside where you’ll find it (![Mac OSX Terminal icon](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/terminal_icon.png)).

If you double-click on it, a Terminal window should open looking a bit like this:

```
Last login: Thurs Jan 01 13:01:04 on ttys001
Anne-Smiths-MacBook-Pro:~
```

You do most things in Terminal by typing a command you want to run, its options and pressing the **Enter** key to run it.

### Some things to remember

#### The cursor prefix

Terminal puts some text before your cursor to give you some information. For example, with the Terminal  shown above it would appear like this to begin with:

```
Anne-Smiths-MacBook-Pro:~ annesmith$
```

If you then type `open .` it would appear as:

```
Anne-Smiths-MacBook-Pro:~ annesmith$ open .
```

It’s important you remember that the bit before isn’t part of your command.

#### Keeping sight of your cursor

The first thing that’s odd about using Terminal is that because everything you do is through typing, you quickly fill up your screen. If you start losing where you are, you can clear everything by typing:

```
clear
```

All that text is still there (which is more useful than you might think at this point) but it's been moved up, out of sight. Try scrolling and you'll see what I mean.

## Running a command

The thing you probably do more than anything else on a Mac is open a Finder window so let's start with that.

### In the GUI

To open a Finder window, click the Finder icon in the dock:

![finder](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/finder_icon.png)

### In Terminal

Type the following:

`open .`

Both of these should open a Finder window set to your home directory.

### What just happened?

You just ran a program called `open` which can be used to open directories. You told it to open `.` which means ‘the current folder’ in Terminal-speak.

### Stopping a command

Most of the commands here work so quickly you won’t have to wait for them to finish but this won’t always be the case. If you need to stop a command at any point you can do so by pressing ‘ctrl + c’.

## Getting an idea of where you are

### In the GUI

Your Finder window should have a bar at the bottom showing the location of the current folder on your computer:

![Picture of a Finder window with the path bar highlighted](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/path_bar.png)

If you can’t see one, turn it one by clicking on **View** in the top menu bar then select **Show Path Bar** from the drop down menu.

### In Terminal

Type the following:

`pwd`

You should see the location of the current folder printed out. It should look something like this:

```
/Users/annesmith
```

This is known as a **path** and should match the one at the bottom of your Finder window. The only differences are:

1. the path in Finder starts with **Macintosh HD**
2. instead of having arrows as separators, the path in Terminal has forward-slashes (/)

The `pwd` command means **Present Working Directory**. If you ever get a bit lost using Terminal, type `pwd` and it will show you where you are.

## Seeing what’s in that directory

### In the GUI

Because Finder is a visual interface, you should be able to just see what’s in the directory you’re in:

![Picture of the Finder window showing the home folder](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/home_folder.png)

If you click on a file, the panel to the right will show you some information about it:

![Picture of the Finder window with a file selected, showing the right-hand panel](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/file_details.png)

### In Terminal

Like many things in Terminal, basic tasks aren't always as easy as using the GUI but if you want to do more complex things, you have a lot more options.

To see a listing of what’s in the directory, type the following:

`ls`

You should see something like:

```
Desktop    Documents	Downloads    notes.txt
```

Try passing a 'flag' to the command:

`ls -l`

Flags are options you send to commands, usually in the form of letters prefixed with a hyphen, that change what the command does when it runs.

You should see something like:

```
drwxr-xr-x   3 annesmith  admin   102 01 Jan 11:56 Desktop
drwxr-xr-x   2 annesmith  admin    68 01 Jan 11:56 Documents
drwxr-xr-x   2 annesmith  admin    68 01 Jan 11:56 Downloads
-rw-r--r--   1 annesmith  admin    11 03 Jan 22:48 notes.txt
```

The `-l` option tells the `ls` command to list the results in ‘long format’ which gives a range of details on each file and directory, a bit like clicking on a file in the GUI above.

The `ls` command has a load of flags you can use to get more information about the contents of a directory. The main other one you might find useful to add is `a`. Try typing the following:

`ls -la`

You should see a lot of 'hidden' files that didn’t show up before. Something like:

```
-rw-r--r--   1 annesmith  staff  6148 03 Jan 22:47 .DS_Store
-rw-r--r--   1 annesmith  staff     0 01 Jan 12:28 .bash_history
-rw-r--r--   1 annesmith  staff     0 01 Jan 12:28 .bash_profile
-rw-r--r--   1 annesmith  staff     0 01 Jan 12:28 .bashrc
drwxr-xr-x   3 annesmith  admin   102 01 Jan 11:56 Desktop
drwxr-xr-x   2 annesmith  admin    68 01 Jan 11:56 Documents
drwxr-xr-x   2 annesmith  admin    68 01 Jan 11:56 Downloads
-rw-r--r--   1 annesmith  admin    11 03 Jan 22:48 notes.txt
```

By default, Macs won’t show files that start with a period. They're normally used by other programs so don’t need to be seen by normal users. Nonetheless, they are there in your GUI, Finder just doesn’t show you them.

If you want to see them in Finder, [you can make them appear](http://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/), in which case you’d see something like this:

![Picture of Finder window showing hidden files](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/hidden_files.png)

## Moving around

### In the GUI

Click on the directories you want to move to, for example, you would click on **Documents** to move to it:

![Selected directory in Finder](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/selected_folder.png)

### In Terminal

Type `cd` which means ‘Change Directories’.

For example, to move to the `Documents` folder you would type `cd Documents`.

Most of the time you’ll move around relative to the directory you’re in like above. Sometimes though, you need to know exactly where the directory is you’re moving to. In those cases, you need its full path (see the note on the `pwd` command above for a reminder of what a path is).

### Following a full path

A good way to understand paths is to try following the one to the current directory in both Finder and Terminal. Before you start, keep a copy of either version of the path.

#### In the GUI

1. double-click on **Macintosh HD** in the path bar to go to the start
2. select each folder in the path until you get to your home directory

#### In Terminal

Type `cd /` followed by each folder in the path, connected with a forward-slash. An example would be to type `cd /Users/annesmith` to change to the home directory shown in the examples.

## Making new directories

### In the GUI

Bring up the contextual menu for the Finder window (usually a two-finger tap) and select the ‘New Folder’ option. Enter the name of the folder as ‘temp’.

![Picture of the new directory being created](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/contextual_menu_new_folder.png)

![Picture of the new directory being named](https://dl.dropboxusercontent.com/u/1173486/misc/terminal_tutorial_screenshots/new_folder_naming.png)

### In Terminal

Type `mkdir temp`.

## Copying things

### In the GUI

Bring up the contextual menu for the Finder window and select the ‘Copy “temp”’ option. Bring the menu up again and select the ‘Paste Item” option.

You can rename it to ‘temp_2’ by double-clicking on its name and changing the text.

### In Terminal

Type `cp temp temp_2`.

## Moving things

### In the GUI

Drag the directory to where you want it. For example, dragging the new ‘temp’ folder onto the ‘Documents’ folder will move it into ‘Documents’.

### In Terminal

Type `mv temp Documents/temp`.

## Running some JavaScript with Node

All of the above should give you an idea of what happens when you run the prototyping app:

`node start.js`

The `node` command is run with the file `start.js` as an option. What is actually happening is the `node` interpreter is running the code inside `start.js` which in this case starts the prototyping app.

The same rules apply so if you want to stop it you can still press ‘ctrl + c’ to do so.