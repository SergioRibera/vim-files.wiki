# Examples
### CreateDir
With vim open in the path `~/Projects/test`, I call the `VimFiles#CreateDir()` function, and enter `python/component`, the result is that now I have this complete path `~/Projects/test/python/component` <br/>
![](https://raw.githubusercontent.com/SergioRibera/vim-files/main/doc/dir.gif) <br/>
### Create File
m open in the path `~/Projects/test`, I call the `VimFiles#CreateFile()` function, and enter `python/view/User.py`, the result is that now the file is created and also opened, if not have the necessary folders created, the function will create them automatically and recursively <br/>
![](https://raw.githubusercontent.com/SergioRibera/vim-files/main/doc/file.gif)