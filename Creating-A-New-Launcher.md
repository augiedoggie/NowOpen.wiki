# The 3 Basic Steps To Creating A Launcher

1. Duplicate the `Now Open` application file and rename it to something meaningful

2. Change any needed options using the [`FileTypes`](#the-filetypes-application) application (signature, supported file types, icon)
		- `Signature` must be unique for every launcher created

3. Double click the launcher to open the [settings window](#launcher-settings-window) where the command can be changed

You may need to run the launcher once for it to show up in the Haiku `Open with...` menu or as a file handler in the [`FileTypes`](#the-filetypes-application) application.  In addition, launchers that have `Folder` or `Volume` in their supported file types seem to need a full reboot of Haiku in order to show up.


## Launcher Settings Window

![SettingsWindow](SettingsWindow.png)


### File Open Command

This is the command which will be run when the launcher is asked to handle opening of any supported file types.  This includes opening a file by double clicking in `Tracker` and the `Tracker` `Open with...` menu (or any other method of opening an application using a Haiku `entry_ref`)

The command supports the basic keywords `%file%` and `%files%` which will be replaced when it is run.  When using the keywords it is advisable to put an ampersand(`&`) after the command so that it runs in the background and doesn't block other commands from running.  This is done automatically when no keywords are used.

- When no keywords are used then all files passed to the launcher are combined into one list and run once. (example:  /bin/ls '1.txt' '2.txt' '3.txt')

- Using the `%files%` keyword is similar to this except that you may choose where the list of files appears in the command line.

- Using the `%file%` keyword will launch the target application multiple times, once for each file. (example: /bin/ls '1.txt'; /bin/ls '2.txt'; /bin/ls '3.txt')

*file names will be automatically quoted to handle spaces and other characters but the command will not and should be quoted/escaped as needed*


### Regular Launch Command

This option allows for setting a command that will be run when the launcher itself is opened, via double click from `Tracker` for example.  Once this option is set then you will no longer be able to enter this settings window without removing a special BFS attribute from the launcher binary.

To remove the BFS attribute you can use a command such as:
```sh
~> rmattr FinishedCommand /path/to/MyLauncher
```


### Extra Attributes

The button in the settings window is a convenience function which will open the launcher application in the [`FileTypes`](#the-filetypes-application) application.  The same can be accomplished by right clicking the launcher and choosing `Open with... > FileTypes`.  In [`FileTypes`](#the-filetypes-application) you may edit the application signature, supported mime types, icon, and comments. 


## The `FileTypes` Application

![FileTypes](FileTypes.png)

**ToDo**
