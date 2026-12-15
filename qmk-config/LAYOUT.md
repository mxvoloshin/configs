# Corne (crkbd/rev1) layout: mxvlshn

Four layers. Images are generated from `keymap.c`.

Home-row mods are removed: the A S D F and J K L ; keys are plain letters now.
On Layer 2, shortcuts switch between Windows and macOS keys based on the detected host OS.

Key colours: beige = letters, purple = Layer 2 navigation and shortcuts, orange = layer keys, green = symbols, teal = numbers, pink = lights, grey = other.

## Layer 0: Base
![Layer 0](images/layer0.png)

## Layer 1: Symbols
Hold the right thumb key (`MO(1)`).

![Layer 1](images/layer1.png)

## Layer 2: Navigation and shortcuts
Hold the left thumb key (`MO(2)`).

Shortcut keys send these on each OS:

| Key | Windows | macOS |
|---|---|---|
| Lock | Win+L | Ctrl+Cmd+Q |
| Snip | Win+Shift+S | Cmd+Shift+4 |
| Close tab | Ctrl+F4 | Cmd+W |
| PrtSc | PrtSc | Cmd+Shift+3 |
| Copy | Ctrl+C | Cmd+C |
| Paste | Ctrl+V | Cmd+V |

If the host OS is not yet detected, the Windows version is sent.

![Layer 2](images/layer2.png)

## Layer 3: Lights and numpad
Reach it from Layer 1 or Layer 2 with the middle thumb key labelled "Layer 3" (`MO(3)`).
Top-left toggles the LEDs. Hue and brightness keys are on the left column. The right side is a numpad.

![Layer 3](images/layer3.png)
