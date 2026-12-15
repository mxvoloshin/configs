# Flashing the Corne on a Mac

This is the process used on a Mac mini. The board uses the Atmel DFU bootloader
(USB ID `03eb:2ff4`, shows as `ATm32U4DFU`), so the flash tool is `dfu-programmer`.

## 1. Install the tools

```bash
brew install dfu-programmer
python3 -m pip install --user qmk
```

Add the QMK CLI to your PATH:

```bash
export PATH="$HOME/Library/Python/3.9/bin:$PATH"
```

Install the AVR compiler. Homebrew requires you to trust these formulas first:

```bash
brew tap osx-cross/avr
brew trust --formula osx-cross/avr/avr-gcc@9
brew trust --formula osx-cross/avr/avr-binutils
brew install osx-cross/avr/avr-gcc@9 osx-cross/avr/avr-binutils
```

## 2. Get the QMK firmware source

```bash
git clone --depth 1 https://github.com/qmk/qmk_firmware.git ~/qmk_firmware
cd ~/qmk_firmware && git submodule update --init --recursive --depth 1
qmk config user.qmk_home="$HOME/qmk_firmware"
```

## 3. Copy the keymap in and compile

```bash
mkdir -p ~/qmk_firmware/keyboards/crkbd/keymaps/mxvlshn
cp keymap.c config.h rules.mk ~/qmk_firmware/keyboards/crkbd/keymaps/mxvlshn/
```

Do not copy `keymap.json` into the build folder. QMK builds from the JSON when it's present, and the build then fails.
Also make sure `keymap.c` has no `#ifdef OTHER_KEYMAP_C` block. This keymap is one file, so that block would include it twice.

```bash
cd ~/qmk_firmware
qmk compile -kb crkbd/rev1 -km mxvlshn
```

The output is `crkbd_rev1_mxvlshn.hex`. This repo also includes a copy of the built file.

## 4. Flash each half

Flash one half at a time. Unplug the other half, including the TRRS cable.

1. Plug in the half you're flashing.
2. Click the reset button on the controller **once**. Don't hold it down.
3. Right away, run:

```bash
cd ~/qmk_firmware
dfu-programmer atmega32u4 erase --force
dfu-programmer atmega32u4 flash crkbd_rev1_mxvlshn.hex
dfu-programmer atmega32u4 reset
```

If `dfu-programmer` says it can't find a device, check that the bootloader appeared:

```bash
system_profiler SPUSBDataType | grep -B2 -A3 ATm32U4DFU
```

If it's missing, click reset again and run the commands within a few seconds.
If it still doesn't show up, try a different USB cable. Some cables only charge.

4. Unplug that half, plug in the other one, and repeat steps 2 and 3.
5. Reconnect both halves with the TRRS cable.

## 5. Test

- **Layer 2 on a Mac:** Copy, Paste, Lock, Close tab, and Snip should send the macOS shortcuts.
- **Layer 2 on Windows:** the same keys should send the Windows shortcuts.
- **Home row:** A S D F J K L ; should type plain letters.
- **Both halves:** check keys on both sides.

## Notes

- Detection takes a moment after plugging in, so the first keypress after boot may send the wrong shortcut.
- If the host OS is unknown, Layer 2 sends the Windows shortcuts.
