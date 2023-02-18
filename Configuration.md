# Configuration

The config location should be present in you local config dir
Run this command to print the directory:

```bash
python -c "import appdirs; print(appdirs.user_config_dir('dooit'))"
```

## Sections

:warning: For rendering colored/styled texts have a look at [Markup Syntax](https://rich.readthedocs.io/en/stable/markup.html?highlight=from_markup#markup-api) and [Text Class](https://rich.readthedocs.io/en/stable/text.html)

:warning: The default colors are used as nord colors and not ansi colors due to [this reason](https://github.com/Textualize/textual/blob/main/FAQ.md#why-doesn't-textual-support-ansi-themes)
### Colors



These are just color global variables you can set!
For example:

```python
black = "#2e3440"
white = "#e5e9f0"
grey = "#d8dee9"
red = "#bf616a"
frost_green = "#8fbcbb"
cyan = "#88c0d0"
green = "#a3be8c"
yellow = "#ebcb8b"
blue = "#81a1c1"
magenta = "#b48ead"
orange = "#d08770"
```
Colors red, yellow and green are used in the app\
The others can be used in other config options as desired :D

## General settings

These are some basic global settings for the app
```python
BACKGROUND = black
BORDER_DIM = white
BORDER_LIT = cyan
```

BACKGROUND decides the background of the app
BORDER_DIM is the color for unfocused pane of the app (between todos and workspaces)
BORDER_LIT is same, but for the focused pane

## Dashboard
The dashboard variable is a list of TextTypes (str or rich's [Text](https://rich.readthedocs.io/en/stable/text.html)) that can be rendered as a dashboard!\
You can also include a list inside list to maintain the same alignment for different lines

For example:
```python
ART = some_ascii_art
QOUTE = some_qoute
STATS = [
     f"Completed: {completed}",
     f"Pending: {pending}",
     f"Overdue: {overdue}",
]
PAD = " "
DASHBOARD = [ART, QOUTE, PAD, STATS]
```

Everything is rendered with center alignment independent of other items \
but putting them in an array will try to make them all align same
For example:

With alignment:

![image](https://user-images.githubusercontent.com/97718086/219868544-4756585c-fbe2-42be-a1d0-89c19f54b587.png)

Without alignment:

![image](https://user-images.githubusercontent.com/97718086/219868554-ba1c5a5e-1039-47f9-8ba8-c1805cce0fd3.png)


***

## Workspace

## TODOS

## BAR

## KEYBINDINGS
