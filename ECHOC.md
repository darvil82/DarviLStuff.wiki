## Downloading
Downloading this script is fairly easy, head over to it [in the repo](https://github.com/L89David/DarviLStuff/blob/master/echoc.bat), and hold **ALT** while clicking on **'Raw'**.

![image](https://user-images.githubusercontent.com/48654552/102651718-4b918200-416d-11eb-847d-8c142bba5959.png)

The download should start automatically. If you get a warning telling that the file is dangerous, make sure that you select **'Keep'**. (I swear, this script isn't dangerous lol)

## Installing
This script needs to be called from an already open instance, so in order to do so, we need to open our **CLI** (CMD or PowerShell), and `CD` to the directory where the script is located, then, using just `ECHOC` will execute it.

If you want to be able to execute this script anywhere (which is common), you will need to move it to a folder specified in the `PATH` environment variable (For example, C:\Windows). Note that you can add any folder in your system to `PATH`, [here is a webpage explaining how to do so.](https://www.itprotoday.com/cloud-computing/how-can-i-add-new-folder-my-system-path)

## Usage
The usage of this script isn't anything really special, it basically works like a built-in command (kind-of) with parameters. To display the help, type in `ECHOC /?`. Feel free to ship it with your own scripts, you can of course call it from other batch files, but you will need to use `CMD /C` after running it, so it runs in a subshell.

***

![image](https://user-images.githubusercontent.com/48654552/102719837-af908380-42f0-11eb-8f43-07cb97937f15.png)