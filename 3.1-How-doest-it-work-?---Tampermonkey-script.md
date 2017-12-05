## `@Match`
The most important question is when the script should be enabled?

For this, I use the following meta-data : `// @match        */sonora/Admin?op=i`.

This link redirectes you to the scripts' front page.

## `$('#rightpane').bind('DOMSubtreeModified', ...);`
Okay, this is the tricky part.

When you click on a Script, the right panel (`#rightpane`) will be updated. 

When the panel is updating, 3 things are done : 
1. I memorize the current script name.
2. I inject the `<script>` element at the end of `<head>` element with the path to `ace.js`.
3. Finally, I wait until the script is completely loaded.

### Why do I memorize the script name ? 

1. Because the event `'DOMSubtreeModified'` occurs a lot of time and sometime it's create more than 1 `<script>` element.
2. When you click a second time on your script, it shows the default Case360 editor which is pretty nice to see if your modification are correctly saved and shown.

## `GM_wait()`
This method waits until the `ace.js` is fully loaded and when it's done, will inject the `ext-language_tools.js` and wait until the script is also fully loaded.

* `ace.js` is the editor it-self with the mode, theme, ...
* `ext-language_tools.js` allows the autocomplete and snippets.

### Why do I load them seperatly ?

This is pretty easy : the `ext-language_tools.js` needs that `ace.js` is fully loaded. If not, you will receive a beautiful error : `ace not defined` and autocomplete won't work. :)

## `GM_initializeEditor()`
First and foremost, Ace need a `div` to be created. The Case360 script is in a `<textarea>` ...

So : 
1. I insert a `<div id=...>` just before the Case360 `<textarea>`.
2. I initialize the ace editor with mode and theme on my `<div>`.
3. I copy the width, height and value of the `<textarea>` to the `<div>`.
4. I **hide** the `<textarea>`.

### Events
I put 2 events : 
* `onChange` : each change in the editor will be copied in the textarea.
* `onChangeCursor` : compile the script.

### Why copy the value into the `<textarea>` ?
I did that to not fully reimplement all the Save logic behind the **Save** button.

I hope this explanation have enlightened you.
Feel free to contact me if you have any questions/feedbacks
