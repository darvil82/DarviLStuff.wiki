# prompt.js

Create custom prompt windows that may contain text, buttons, and inputs.

![image](https://user-images.githubusercontent.com/48654552/143162759-8b379c6b-e004-4e9a-9966-97f173616cc7.png)

In order to use this script, add the next tag on your HTML document:
```html
<script src="https://darvil82.github.io/DarviLStuff/web/promptTest/prompt.js"></script>
```

Though, [downloading the script](https://github.com/DarviL82/DarviLStuff/blob/master/web/promptTest/prompt.js) is recommended since it includes JSDocs that may be helpful.



## Basic functions

### showAlert() function
A prompt window that will display a message to the user. Similar to the `alert()` built-in.

```ts
showAlert(title: string, body: string)
```
 * {string} title - The title of the prompt
 * {string} body - The body of the prompt

![image](https://user-images.githubusercontent.com/48654552/143163054-4f2f44a6-3724-4fb3-b745-8705d121bdde.png)


### showConfirm() function
A prompt window that will ask the user to select Ok or Cancel. Similar to the `confirm()` built-in.

```ts
showConfirm(title: string, body: string, okCallback: () => void, cancelCallback?: () => void)
```
 * {string} title - The title of the prompt
 * {string} body - The body of the prompt
 * {function} okCallback - The function to call when the user presses the OK button
 * {string} cancelCallback - The function to call when the user presses the Cancel button

![image](https://user-images.githubusercontent.com/48654552/143163524-3c41ec96-fef6-41f2-af5f-85c62d82b80d.png)


### showPrompt() function
A prompt window that will ask the user to input a value. Similar to the `prompt()` built-in.

```js
showPrompt(title: string, body: string, callback: (value: string) => void, defaultValue?: string)
```
 * {string} title - The title of the prompt
 * {string} body - The body of the prompt
 * {function} callback - The function to call with the value of the input when the user presses the OK button
 * {string} defaultValue - The default value of the input

![image](https://user-images.githubusercontent.com/48654552/143163728-501954fc-cf81-44d8-9878-41f60bddda8f.png)




## Creating custom prompt windows
In order to create a new prompt, create a new instance of `Prompt`.


### Prompt
 A prompt window that may have some properties like text and items
```ts
Prompt.constructor(title: string, body: string, itemsArray?: PromptItem[], isVertical?: boolean)
```
 * title - The title of the prompt window
 * body - The body of the prompt window
 * itemsArray - The array of items to add to the prompt window
 * isVertical - Whether the items should be displayed vertically or horizontally

#### Methods
 * show() - Generate the prompt window with all the elements, and show it.
 * Prompt.display() - Shows the prompt window with the elements already added
 * Prompt.hide() - Hides the prompt window

#### Properties
 * Prompt.isShown - Return the state of the window

The array of items must contain Prompt Item objects, which are explained below.



### PromptButton
A prompt button that can be pressed by the user.
When the user presses it, the callback supplied will be called.
```ts
PromptButton.constructor(text: string, colorsArray?: string[], callback?: () => void, width?: string, closePromptOnPress: boolean = true)
```
 * text - The text to display on the button
 * colors - CSS colors to use for the gradient of the button background
 * callback - The function to call when the button is pressed
 * width - CSS width of the button
 * closePromptOnPress - Will the prompt be closed when the button is pressed?

#### Methods
 * press() - Call the callback function and hide the prompt if the closePromptOnPress property is true



### PromptInput
A prompt input that lets the user enter text.
The value entered can be obtained through the `value` property.
```ts
PromptInput.constructor(placeholder?: string, defaultText?: string, width?: string, callback?: (value: string))
```
 * placeholder - The placeholder text to display in the input
 * defaultText - The default text value inside the input
 * width - CSS width of the input box
 * callback - The function to call with the value when the Enter key is pressed

#### Properties
 * value - Return the value entered by the user




### PromptOptionList
A prompt input that lets the user select an option from a list of options.
The value entered can be obtained through the `value` property, and the index it in the options array with the `index` property.
```ts
PromptOptionList.constructor(optList: string[], selectedIndex?: number, width?: string, callback?: (value: string, index: number)
```
 * options - An array of options (strings) to display in the list
 * selectedIndex - The index of the selected option by default. Default value is 0.
 * width - CSS width of the input box
 * callback - The function to call with the value and index when the value is changed

#### Properties
 * value - Return the value entered by the user
 * index - Return the index of the selected option on the options



### PromptSpacer
A prompt spacer that basically just adds a little space between the prompt items.
```js
PromptSpacer.constructor(width?: string, shapeWidth?: string, shapeColor?: string)
```
 * width - The CSS width of the spacer
 * shapeWidth - The CSS width of the spacer shape
 * shapeColor - The CSS color of the spacer shape




## Examples
This example will show the window below:
```js
new Prompt(
	"Change text",
	"Select text for the H1 element",
	[
		new PromptOptionList(
			["stuff", "adios", "idk", "another option"],
			null, null,
			value => {console.log(value); Prompt.hide()}
		),
		new PromptSpacer(null, "4px"),
		new PromptButton("Cancel", ["red", "darkred"]),

	],
	true
).show()
```
![image](https://user-images.githubusercontent.com/48654552/143170011-d43ca0df-14a1-4ba2-a28c-74ec63cc2d5a.png)

When selecting an option, the value will be printed on the console.