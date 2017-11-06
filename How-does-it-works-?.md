First and foremost, if you want to add/change something I suggest you consult the Ace editor's [API](https://ace.c9.io/#nav=api) or their [Github Wiki](https://github.com/ajaxorg/ace/wiki).

So the main point, how does it work ?

There are **4** scripts which rule the world :
### [The Tampermonkey user script](https://github.com/pwasilewski/Case360-editor/wiki/How-doest-it-work-%3F---Tampermonkey-script)
This script allows to inject the `<script>` element into the script page.

It will also manages the events and contact the java code to compile the Case360 script.

### [snippets\case.js](https://github.com/pwasilewski/Case360-editor/wiki/How-doest-it-work-%3F-Snippets)
This script is pretty interesting ! On `Ctrl-Space`, you will get a list of snippets which allows to put a piece of code and use tabs to complete the interesting fields.

How did I make it ? I just copied the java snippet, cleaned it and finally add the interesting parts.

### [mode-case.js](https://github.com/pwasilewski/Case360-editor/wiki/How-doest-it-work-%3F-Mode)
This file is pretty big but only the last 100 lines matters.

It defines which words are keywords, constants, class, ... 
It also allows to make regex and add built-in or custom attribute.

### theme-piwi.js
I created this file (still based on the java one) to make a theme which looks like the Dark+ from Visual Code Studio.

So based on the attribute defined in mode-case.js, you can edit the style of the editor.
