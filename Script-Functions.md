See the [demo scripts](https://github.com/morgana-x/Html5-Visual-Novel-Engine/blob/main/script/test_script.js) for more info

You must end each instruction/function with a semi-colon (;)

There is currently no support for comments because I'm dumb and lazy :)

scripts must be added to the `scripts` dictionary
such as
```js
scripts["myNewScriptId"] = `
set_character(0);
set_text("Hello world!");
wait_input();
`
```

whenever you add a new javascript file in the scripts folder containing your new scripts,
make sure to add them to the html document under `<script src="script.js"></script>`

example
```html
<html lang="ja-jp" \>
	<meta charset="utf-8">
	<body>
		<canvas style="position: absolute;
	top: 0;
	left: 0;" id ="canvas"></canvas>
		<script src="language.js"></script>
		<script src="translation.js"></script>
		<script src="dialouge.js"></script>
		<script src="load_asset.js"></script>
		<script src="character.js"></script>
		<script src="render.js"></script>
		<script src="script.js"></script>
		<script src="script/test_script.js"></script>
		<script src="input.js"></script>
		<script src="main.js"></script>
	<body>
</html>
```

# set_character
Changes the character which:
- Changes the textbox's name value
- Changes the textbox's bustup folder location
```py
set_character(int id);
```

# set_text
Changes the textbox's current text
```py
set_text(string text);
```
# set_variable
Changes a variable which is also stored in the save file
```py
set_variable(string id, int/string value);
```
You can show it when using `set_text` by doing
```
set_text("Hello world! This variable is [var coolVariableId]");
```
The [var insertVariableIdHere] is replaced with the variable's value

# set_emote
Changes the textbox's character emotion
```py
set_emote(string emote);
```

# wait_input
Pauses the execution of the script until the player has pressed the standard input button
```py
wait_input();
```

# print
Prints text to the console
```py
print(string text);
```

# load_script
Loads a script with the specified id
```py
load_script(string id);
```

# play_sound
Plays a sound at the given location, relative to the sound/ folder
```py
play_sound(string path);
```
# stop_sound
Stops all sounds
```py
stop_sound();
```

# play_music
Plays a song relative to "sound/music/"
```py
play_music(string path);
```

# stop_music
Stops the current song
```py
stop_music();
```

# clear_dialouge
Clears all dialogue data, not recommended to be used as it causes a flicker
```py
clear_dialouge();
```

# set_bg
Sets the background image to the specified path, relative to the image/background/ folder
make sure to include .jpg/.png etc
```py
set_bg(string path);
```

# goto
Sets the current position of the script to a certain line
```py
goto(int position);
```

# choice
Sets up a choice, that when selected it will either use goto, or load a new script depending on the result.
Can have infinite choices as long as it follows the format below.
```py
choice(string textOfChoice1, int/string destination1 [int for goto, string for load_script], string textOfChoice2, int/string destination2 ...);
```