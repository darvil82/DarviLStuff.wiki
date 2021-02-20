<h1>VIRINT</h1>
Virint is a script that allows the user to paint on a canvas on the Windows console with different colors.
Supporting the ability to save and load your pixel arts.

![image](https://user-images.githubusercontent.com/48654552/108505311-75733c00-72b7-11eb-89ae-0a059ea99ea2.png)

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
When selecting a file to load, you can select any type of file, as long as it has been created by VIRINT. The path specified can be relative and absolute. If the file specified has been created in an older version, a warning will be displayed. (Resaving the file will remove the warning)

### Using the menu
![image](https://user-images.githubusercontent.com/48654552/108507433-9ab57980-72ba-11eb-9b58-645157b49dd1.png)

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
Sometimes the canvas is so big that you can't reach the other side of it by just pressing the movement continuously. Use the Coordinate Selector to select the coordinate to move directly.
> **Note:** The value format must be as follows: `<posX>-<posY>`

> **Example:** Moving to the center of my canvas, which is 64x32 pixels big:\
> ![image](https://user-images.githubusercontent.com/48654552/108579652-3cbf7b00-7328-11eb-99d3-da51fe0ca5aa.png)

> **Note:** Pressing ENTER without entering any value will move the cursor to position X1 and Y1.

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


<h1 align="center">Work in Progress</h1>