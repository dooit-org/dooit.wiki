# Setting up keybindings in dooit!

Keybindings in dooit can be of two types!
- Single key input
- Multiple key input

:spiral_notepad: If you are not sure which keybinding to use.. run `textual keys` and use the `key` attribute 

![image](https://user-images.githubusercontent.com/97718086/219878871-011b756f-667e-43bb-9524-9e42036c7068.png)

No coming to keybindings
If a key bind contains multiple characters please wrap it with `<>`
Take the example of the picture above:
First keypress is `ctrl+k` so you should use this as "<ctrl+k>"
The second keypress is `s` which can be used simply as "s"

This is an example of `Single key input`

For `Multiple key input`, Consider these two examples:

- You want the key bind to be the first press `ctrl+k` and then `s`\
Use: `"<ctrl+k>s"`

- You want keybinding to be first `ctrl+k` and then `ctrl+s`\
Use: `"<ctrl+k><ctrl+s>"`

# Setup keybinds in config file:
If you go into the help menu of the app you can see three columns:

![image](https://user-images.githubusercontent.com/97718086/219879585-504bf94a-7d51-4f91-b10b-922b44d69263.png)

The marked columns have the command name to attach these keys to :)
You can set these in the config file. Example:

```python
keybindings = {
    "switch pane": "<tab>",
    "sort menu toggle": "<ctrl+s>",
    "start search": ["/", "S"],
    "remove item": "xx",
    "edit tags": "t",
    "edit effort": "e",
    "edit recurrence": "r",
}
```

```
You can either use a string or a list of strings\
The list means that the command will execute if any of the keybindings inside of the list is triggered
```

:warning: Please don't use a keybind in a function that is a prefix of some other command
For example, if you are using the `j` key as a key to move down, then don't use `jk` as a key to go back to normal mode \
because then the `j` key will not be recognized as there is no timeout function built into dooit. It can be implemented in the future tho :)
