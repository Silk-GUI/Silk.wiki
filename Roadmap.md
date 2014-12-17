
## 0.3

- [x] Terminal
- [ ] Text Editor create files
- [ ] File picker to save files
- [ ] File Explorer create folders
- [x] Multiple windows for one app
- [x] App manager 
- [x] App menu

## 0.4

- [ ] Improve UI
    - [ ] Make colors lighter so dark icons display better
    - [ ] Change light icons to darker colors
    - [ ] Have app menu appear over the desktop instead of beneath taskbar
    - [ ] App menu shows open windows
    - [ ] Search apps and titles of open windows in app menu
- [ ] Fix Bugs
- [ ] Start writing testes
- [ ] File Manager
    - [ ] Create new files
    - [ ] Rename files and folders
    - [ ] Favorite folders
- [ ] Core
    - [ ] Detect added or removed apps
    - [ ] API for apps to restart an app (ex. task manager can restart the text editor)
- [ ] Terminal
    - [ ] On open creates window and maximizes
    - [ ] Uses bin-nsh instead of bash

## Todo
An incomplete list of what needs to be done

Features
- [ ] tests
- [ ] task manager 

Window Manager
- [ ] maximize/restore windows
- [ ] drag windows
- [ ] resize windows


API
- [ ] change window title

Window.json
- [ ] disable running in remote
- [ ] fix urls when remote.  localhost:3000/fileExplorer/index.html -> remote.address.com/fileExplorer/index.html


     "remote": {
         "enabled": true,
         "fix-url": true
      }


Bugs
- [ ] Crashes when app has error
- [ ] Crashes when app doesn't have server files

## Completed
## 0.2

Window Manager
- Active Window - completed
- Close Window - completed
- style open programs in taskbar - completed
- clock - completed

Silk
- Default Programs - completed

File Explorer
- styling - completed

Text Editor
- Warn before opening file if one is open that is edited


### 0.1


**Methods**  - Completed

Duplicate meteor.js methods to allow easy communication between the server and client.  There are some limitations.  See the wiki page for details.


**Basic Window Management** - Completed

This first version will have a taskbar on the bottom and allow opening, closing and minimizing windows.  Windows will be maximized and non resizable.  Apps are opened in iframes.

**File Explorer**  - Completed

There will be a basic file explorer for navigating the files and folders.  It will allow going up one level, show the current path, and open folders when they are clicked.  It will try opening files in a text editor.

**Text Editor** - Completed

There will be a simple text editor that will open when a file is opened in the file explorer.  It will be able to save the file after edited.