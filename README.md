# Window Cat widgets for Cinnamon

A cat at a window with the clock and weather, a battery with a face, a small stock list, and an optional quick settings panel. They all share one theme.

Made using Claude, Anthropic's AI.

![The widgets in five of the seven themes](preview.png)

## Where it works

Only on Linux with the **Cinnamon** desktop, such as the main edition of Linux Mint.

- In daily use on Linux Mint 27 (Wayland), on a ThinkPad.
- Install and uninstall tested on Cinnamon 6.0 and 6.6 (X11).
- Other distros with Cinnamon should work, but are not tested.
- It does not work on Mint Xfce or MATE, GNOME, KDE, Windows or Mac.

## Install

1. Open [window-cat-widgets.sh](window-cat-widgets.sh) and click the download button (Download raw file) at the top right of the code.
2. Open Terminal and run:

```
bash ~/Downloads/window-cat-widgets.sh
```

It asks which widgets you want. It needs `curl` and `python3`, and never uses sudo.

Quick Settings is off unless you say yes, because it **replaces** the normal network, sound and battery icons on your taskbar.

![The Quick Settings panel](quick-settings.png)

## Set it up

Right click any widget:

- **Theme for all widgets**: Chai, Espresso, Matcha, Blueberry, Lavender, Rose or Midnight.
- **Line up all widgets**: stacks them neatly on one side of the screen.
- **Configure**: your town, 12 or 24 hour clock, Celsius or Fahrenheit, and which shares to show.

## Remove

```
bash ~/Downloads/window-cat-widgets.sh --uninstall
```

This removes the widgets and their settings, and puts back any taskbar icons that Quick Settings replaced.

## What goes online

- The clock sends your town to [Open-Meteo](https://open-meteo.com) to get the weather. If you don't set a town, it uses the main city of your time zone.
- Markets gets prices from Yahoo Finance. This isn't an official Yahoo service, so it may stop working one day. Prices can be delayed.
- Nothing else is sent anywhere.

## Fonts

The letter shapes come from [Fredoka](https://github.com/hafontia/Fredoka-One) and [Nunito](https://github.com/googlefonts/nunito), both under the SIL Open Font License 1.1.
