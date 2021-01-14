# PBAR
PBAR is a batch script that can display formatted progress bars fast and easily. Currently supporting different styles, themes, and sizes.

![preview](https://user-images.githubusercontent.com/48654552/104537150-af4a8600-5619-11eb-9479-b43bd3ecb924.gif)

In this preview, we can see the parameters that are being used with PBAR on every call. Note that we are also using the `/R` parameter (will be explained later) to specify how completed the bar is. We are incrementing the first value on every loop, so you can see it animated. (Progress bars shouldn't be used like this)

***

# Usage
## `PBAR /?`
Displays all the help related to the script.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104537310-04869780-561a-11eb-9020-bc22517e678a.png)



## `/R`
Select a range of two values separated by `-` to display in the progress bar.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104128266-e47b7d80-5366-11eb-8cc3-73b09fd4a528.png)

Here we are specifying the current value that the bar has, and the maximum value, so the bar can be draw correctly. The default value is 0-1.



## `/T`
Select a string to be displayed at the end of the progress bar.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104128535-61f3bd80-5368-11eb-99e0-931839a244b1.png)

Quotes will be needed if our string uses spaces.



## `/Y`
Select the draw mode of the progress bar specified by three numbers separated by `-`. The first number indicates the style of the bar, (horizontal or vertical). The second number sets the set of characters to use for it. The last number specifies the size of the progress bar. Default values are `1-1-20`.

**Available styles:**
1. Horizontal
2. Vertical

**Available character sets:**

![image](https://user-images.githubusercontent.com/48654552/104128926-85b80300-536a-11eb-93fe-ab4691838196.png)

Note that you can add as many themes as you want by editing this part of the script:

![image](https://user-images.githubusercontent.com/48654552/104129049-29a1ae80-536b-11eb-8519-9325c8e2c620.png)

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104537507-60512080-561a-11eb-853f-06defa9f5f37.png)

Here we are drawing a vertical bar (2), with the set of characters that supports this colors (5), and with a size of 7 segments. (7)



## `/S`
Shift the progress bar the number of characters specified. Using negative numbers will shift it to the left. Default value is `1`.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104143721-f4c04680-53c0-11eb-80b0-bbe0c4aad8c0.png)



## `/N`
Do not display the percentage at the end of the progress bar.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104129172-e136c080-536b-11eb-874e-d589be76fdd2.png)



## `/O`
Overwrite content when displaying the bar, use this in scripts.
This will make PBAR draw the bar overwriting all the content in screen that is within it's size. This is what is used to display an incrementing progress bar that is staying in the same place (without creating new lines on every call).

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104129530-98333c00-536c-11eb-92c6-e7813072878e.png)

Here, as you can see, we are calling PBAR two times. On the first call, the bar gets drawn on screen, but in the second call, instead of writing a new bar, it overwrites the old one (because we added `/o`).

![image](https://user-images.githubusercontent.com/48654552/104129597-d6c8f680-536c-11eb-8845-7abb66295663.png)

This is what happens when we remove `/o` on the second call.



## `/P`
Display the range specified with `/R` at the end of the progress bar.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104130533-8a33ea00-5371-11eb-8002-fdcde99fc890.png)



## `/SAVE`
Save all the parameters used in a temporary file (`%temp%\pbar_save.tmp`). The progress bar won't be displayed.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104130580-c9fad180-5371-11eb-9278-99a60db2e5ba.png)



## `/LOAD`
Load all the parameters previously stored with `/SAVE`. If being used, this parameter must be the first one in use. If another parameter of the ones above is specified, it will be added to the current bar, and if it is already defined by the save, it will be overwritten.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104130620-075f5f00-5372-11eb-9dc5-cc4cb47e7664.png)

Here we are loading the parameters that we saved in the `/SAVE` example.

![image](https://user-images.githubusercontent.com/48654552/104130655-32e24980-5372-11eb-8469-811b3da599ac.png)

As you can see, if we add new parameters after `/LOAD`, we can apply them to our saved bar.



## `/CHKUP`
Check if you are using the minimum necessary Windows build for ANSI escape codes and the newest versions of PBAR. If a newer version is found, you will be prompted if you want to open the PBAR file in this repository.

**Example:**

![image](https://user-images.githubusercontent.com/48654552/104130755-c9166f80-5372-11eb-8d97-a8250cc2a098.png)