# VIRINT
Virint is a script that allows the user to paint on a canvas on the Windows console with different colors.
Supporting the ability to save and load your pixel arts.

![image](https://user-images.githubusercontent.com/48654552/108505311-75733c00-72b7-11eb-89ae-0a059ea99ea2.png)

| Table of contents |
| ----------------- |
| [Usage](https://github.com/DarviL82/DarviLStuff/wiki/VIRINT#Usage) |
| [CFG file](https://github.com/DarviL82/DarviLStuff/wiki/VIRINT#CFG-file) |
| [Other Parameters](https://github.com/DarviL82/DarviLStuff/wiki/VIRINT#Other-Parameters) |


<br>
<br>
<br>

***

# Usage
For running the script, you can call it just like any command, or run it directly from your explorer. After running it, a menu like this will be displayed:

![image](https://user-images.githubusercontent.com/48654552/108506572-4fe73200-72b9-11eb-986e-3e63be3e21aa.png)

<br>
<br>
<br>

## Creating a new canvas
### Using the menu
When creating a new canvas, you will be prompted to select the size of it. The formatting for this option is two numbers separated by an `x` (e.g. 64x32) Pressing ENTER without any value will select the default size (the one inside the brackets), which is 32x24.

![image](https://user-images.githubusercontent.com/48654552/108507026-06e3ad80-72ba-11eb-8876-8069593c534d.png)

### Using the parameters
It is also possible to create a new canvas by using parameters. For creating a new canvas, you must use the `/N` parameter. Use `/S` followed by the size of the canvas (e.g. 64x32) to select a size.
> **Example:** `VIRINT /N /S 64x24`

<br>
<br>
<br>

## Loading a file
When selecting a file to load, you can select any type of file, as long as it has been created by VIRINT.

### Using the menu
By default, a file viewer will be displayed showing the contents of the current directory. You can move among the files by using `W` and `S` to move up and down respectively. Press `F` to open the selected file. If the file selected is a folder, VIRINT will open that folder. If the file that you want to load is located in another drive, press `R` to change to the desired drive.

![image](https://user-images.githubusercontent.com/48654552/117545728-4c955400-b027-11eb-8b74-aa23518be7ca.png)

If the file specified has been created in an older version, a warning will be displayed. (Resaving the file will remove the warning)

> **Note:** Any file ending with `.vrnt` will be colored as blue. (This can be changed in the CFG file)

> **Note:** If you prefer to just type the file path, you can disable this file selector by using the `/NoFileMgr` parameter, or by modifying the CFG file. The path specified can be relative and absolute.





### Using the parameters
You can load any file by using the `/L` parameter followed by the filename.
> **Example:** `VIRINT /L "virint_logo.vrnt"`

### Other
You can also load a file by dragging it onto the script. This means that you can also set a file extension to always load with VIRINT, and double click the files to open them with VIRINT automatically.

<br>
<br>
<br>

## The Canvas
The canvas is the main part of this script. Here is where you paint your drawings.

![image](https://user-images.githubusercontent.com/48654552/108510056-55934680-72be-11eb-82d1-b6cda6f88336.png)

### The information
Let's start explaining what you can see from the top to the bottom of the screen.\
At the top, we can see the title bar, which shows the version of the script, and also the file that we are currently modifying.
> **Note:** `*` will be displayed before the filename if there are unsaved changes.

Right under this, we can find the *Color A* and *Color B* indicators, and the coordinates where the brush is located around the canvas. The Color indicators will show the current color selected (Color A) and the secundary color (Color B), which is basically the latest color used before A.

> This is how the brush coordinates are represented dynamically on the canvas. Use the four helpers on every side to help you localize the brush position on screen.
>
> ![image](https://user-images.githubusercontent.com/48654552/108577326-f0247180-7320-11eb-8bcb-14f4a6042a18.png)

Finally, at the bottom we can find the available tools to use:
![image](https://user-images.githubusercontent.com/48654552/108577569-d5063180-7321-11eb-8ea4-a6b393061b37.png)

> **Note:** The toggleable tools will be represented highlighted while being used.

### Moving around
Use `WASD` for moving the cursor arround the canvas. *(W: Up, A: Left, S: Down, D: Right)*

> **Note:** If the canvas gets messy acidentally after resizing the window or similar, press `R` to reload the entire UI and the file that is being edited.

<br>
<br>
<br>

## The Brush Tool (`B`)
The Brush is a toggleable tool which allows you to paint on the canvas with the current brush and color selected. Press `B` to start/stop painting where the cursor is located.
> **Note:** You can of course move the cursor around while having the Brush tool enabled.

<br>
<br>
<br>

## The Erase Tool (`E`)
The Eraser is a toggleable tool which allows to erase pixels on the canvas. Press `E` to start erasing content on the canvas.
> **Note:** The Brush tool **must** be enabled to be able to erase.

<br>
<br>
<br>

## The Color Selector (`C`)
Select a color from the provided list (default terminal colors), or select a custom *RGB* value.

![image](https://user-images.githubusercontent.com/48654552/108578794-3f1fd600-7324-11eb-9f15-9779d2573fb1.png)

> **Note:** The custom RGB value format must be as follows: `<RED>-<GREEN>-<BLUE>`\
> ![image](https://user-images.githubusercontent.com/48654552/108578992-43002800-7325-11eb-8647-79baa3f14ba5.png)

> **Note:** If you want to use black as a color, you can use the Erase tool.

After selecting a color, it will be displayed at the Info bar:\
![image](https://user-images.githubusercontent.com/48654552/108579080-9a9e9380-7325-11eb-952e-399f291d2ff3.png)

<br>
<br>
<br>

## Toggle Color (`T`)
Toggle between *Color A* and *Color B*.

<br>
<br>
<br>

## Brush Type Selector (`Z`)
A simple brush selector is provided to pick another character/characters to paint with. The brush picker will preview the current color selected.\
![image](https://user-images.githubusercontent.com/48654552/108579262-68d9fc80-7326-11eb-8de2-ef76a9abbb21.png)

> **Note:** The selected brush will be displayed at the info bar:\
> ![image](https://user-images.githubusercontent.com/48654552/108579402-fa496e80-7326-11eb-9bad-cf016a112336.png)

<br>
<br>
<br>

## Coordinate Selector (`F`)
Sometimes the canvas is so big that you can't reach the other side of it by just pressing the movement keys continuously. Use the Coordinate Selector to select the coordinate to move directly. 
> **Note:** The value format must be as follows: `<posX>-<posY>`

> **Example:** Moving to the center of my canvas, which is 64x32 pixels big:\
> ![image](https://user-images.githubusercontent.com/48654552/108579652-3cbf7b00-7328-11eb-99d3-da51fe0ca5aa.png)

> **Note:** Pressing ENTER without entering any value will move the cursor to position X1 and Y1.

> **Note:** Use a value of 'E' to move the cursor to the limit of the canvas on the specified axis.

<br>
<br>
<br>

## The Fill Tool (`X`)
It is possible to fill the entire canvas with the current brush configuration (Color and brush type). Lets say you want to apply a red flat background. For doing so, first select the color using the **Color Selector (C)**. Then, the brush with the **Brush Type Selector (Z)**. After selecting everything, press `X` to fill the entire canvas with these options.

> **Note:** If you want to clear the canvas, enable the **Erase tool (E)** before using Fill.

> **Note:** The Fill tool is a destructive tool. This means that after confirming the fill, there will be no way back.

> **Example:** Filling the canvas with a green color, and another brush type:\
> ![image](https://user-images.githubusercontent.com/48654552/108580221-dbe57200-732a-11eb-8a77-58fdc2be2bb8.png)


<br>
<br>
<br>

## Saving a file (`V`)
You can save all of your work by saving your current project. Press `V` to select the file path where the file will be saved. Relative and absolute paths are accepted.\
![image](https://user-images.githubusercontent.com/48654552/110790630-8e955a00-8271-11eb-99ca-a3adc3fb9cd7.png)

> **Note:** Pressing `ENTER` without specifying any filename, will save the project as `Untitled` in the current directory.

> **Example:** Saving the file as `testing.vrnt` in Desktop:\
> ![image](https://user-images.githubusercontent.com/48654552/110791468-88ec4400-8272-11eb-85d2-90fcd8265ea1.png)

After pressing `ENTER`, the file will be compressed (without loosing any data). This operation might take some time depending on the file. **Do not close VIRINT while saving.**

> **Note:** The file compressor can be disabled by using the `/NoCompression` parameter, or by modifying the `vrnt.cfg` file. (This file will be covered later) Disabling it will make files substantially larger, and take longer to load.

<br>
<br>
<br>

***

# CFG file
For preventing the repetition of using parameters when launching the script, you can use a configuration file that VIRINT will read at startup, setting all your custom config automatically. If you would like to create the default `vrnt.cfg` file, use the `/NewCFG` parameter. After running it, the cfg file will be generated at the same directory where the script is located. This is how this file looks from inside:

```php
#VIRINT config file. Use '#' to comment out the values that you don't want to modify.

#Select the default size of the canvas, horizontally and vertically. (20-128)
	Canvas_X=32
	Canvas_Y=24


#Enable/Disable the file compression algorithm. Disabling it will make file saving much faster,
#but files will be much bigger, and they will take more time to load. (0/1)
	NoCompression=0


#Enable/Disable the automatic window resizing. Enabling this option will make VIRINT use a
#secundary console buffer to not clear the original one, but no automatic resizing will be done. (0/1)
	NoMode=0


#Check for updates silently automatically when running the script. (0/1)
	CheckUpdates=0


#Do not warn about old files being loaded. (0/1)
	NoOldWarn=0


#Do not use the file viewer when searching for files. (0/1)
	NoFileMgr=0


#File extension definition. Currently only used to highlight the files with this extension in the
#file viewer. (string)
	file_extension=.vrnt
```

<br>
<br>
<br>

***

# Other Parameters
### `/C`
Compress the specified file with `/L`. This will apply the same compression like when a file is saved (with the file compressor enabled).
> **Example:** Compress the file `"examples_virint\virint_logo.vrnt"`:\
> ![image](https://user-images.githubusercontent.com/48654552/110794963-94416e80-8276-11eb-8f9b-d07648b0de48.png)

<br>
<br>
<br>

### `/NoMode`
Stops resizing the window automatically. Enabling this option will make VIRINT use a secundary console buffer to not clear the original one, but no automatic resizing will be done. This can be useful if you don't want VIRINT to clear your console when running it. Note the difference between using `/NoMode` and not:

| `NoMode` enabled | `NoMode` disabled |
| ---------------- | ----------------- |
| ![image](https://user-images.githubusercontent.com/48654552/110795989-c0a9ba80-8277-11eb-9a0d-a29a318b31d4.png) | ![image](https://user-images.githubusercontent.com/48654552/110796103-e20aa680-8277-11eb-93e6-ae84d14103b1.png)

> In both cases, I did this:
> 1. Run `dir`
> 2. Run `virint /l examples_virint\peter_griffin.vrnt`
> 3. Exit VIRINT

<br>

Since auto-resizing is not a thing while using `NoMode`, if the console is not big enough for displaying the canvas, an error like this will be displayed:

![image](https://user-images.githubusercontent.com/48654552/110796885-c0f68580-8278-11eb-8e79-3de1a01867bf.png)

VIRINT will wait the user to resize the window until it is big enough.

<br>
<br>
<br>

### `/NoOldWarm`
Disables the warning that appears if the user tries to load a file edited in an older version of VIRINT.
![image](https://user-images.githubusercontent.com/48654552/110797295-395d4680-8279-11eb-9c49-1648fe7fa1cb.png)

<br>
<br>
<br>

### `/CHKUP`
Check if you are using the minimum necessary Windows build for ANSI escape codes and the newest versions of VIRINT. If it finds a newer version of it, it will ask for a folder to download VIRINT in. Pressing ENTER without entering a path will select the default option, which is the folder that contains the currently running script, overwriting the old version.
> **Example:**\
> ![image](https://user-images.githubusercontent.com/48654552/110797692-a40e8200-8279-11eb-8a43-ed023f388130.png)