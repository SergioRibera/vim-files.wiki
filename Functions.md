# Functions
All the functions of this plugin create the directories recursively if they do not exist
### Create Dirs
This function recursively creates directories relative to the current path
``` Vim
VimFiles#CreateDir()
```
This function creates the directories specified in the template with the name specified in the input, thus building a file structure within the working path
``` Vim
VimFiles#CreateDirThemplate()
```
### Create Files
this function creates the specified file, also creating the directories necessary for its creation. Example, if you enter `src/style/main.css`, the function creates the non-existent directories and opens `main.css`
``` Vim
VimFiles#CreateFile()
```
this function creates the specified file, just like the previous function, with the difference that it fills the file with the text containing the indicated template
``` Vim
VimFiles#CreateFileThemplate()
```

**Note: All file creation functions, only create the necessary buffers, they don't actually create the file. This means you have to run the command `:w` if you really want to save it**