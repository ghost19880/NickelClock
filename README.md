# NickelClock - Show time while reading

A Nickel mod to show time while reading on Kobo ereaders.

This mod adds a clock to the header or footer while reading a book. It is an 
alternative to [miniclock](https://www.mobileread.com/forums/showpost.php?p=3762123&postcount=6) 
and [NanoClock](https://github.com/NiLuJe/NanoClock).

### Examples

*Header - Left*
![header left](./images/header-left.png)

*Header - Right*
![header right](./images/header-right.png)

*Footer - Left*
![footer left](./images/footer-left.png)

*Footer - Right*
![footer right](./images/footer-right.png)

## Install or Upgrade NickelClock

1. Download the `NickelClock-<version>.zip` file from the [latest](https://github.com/shermp/NickelClock/releases/latest) 
   release. Extract the `KoboRoot.tgz` file from the downloaded file 
   (note: macOS, or some unarchiver programs, may also extract `KoboRoot.tgz` 
   itself. It must be copied as is, so if you only see a `KoboRoot` folder or 
   `KoboRoot.tar` file, disable automatic extraction or try another browser).
2. Copy `KoboRoot.tgz` to the `.kobo` directory on your Kobo, and disconnect 
   it from your computer. The Kobo will reboot automatically.

## Configure NickelCLock

*NickelClock 0.2.0 used a different settings format. When upgrading, settings are 
automatically migrated.*

The clock and battery may be positioned independently in one of four locations: 

**Left header**, **Right header**, **Left footer**, **Right footer**

Positioning and other settings are saved in `.adds/nickelclock/settings.ini`, 
and the default settings file is as follows:

```ini
[General]
Margin=Auto

[Battery]
BatteryType=Level
Enabled=false
Placement=Header
Position=Left
LevelTemplate=%1%

[Clock]
Enabled=true
Placement=Header
Position=Right

```
The following settings may be set. **Note that entries are case sensitive**:

### [General] settings

|Setting|Values|
|-------|------|
|`Margin`|`Auto`, or any whole number greater than zero, up to a quarter of your screen width.|

### [Clock] and [Battery] settings

|Setting|Values|
|-------|------|
|`Placement`|`Header`, `Footer`|
|`Position` |`Left`, `Right`|
|`Enabled`  |`true`, `false`|

### [Battery] settings

|Setting|Values|
|-------|------|
|`BatteryType`|`Level`, `Icon`, `Both`|
|`LevelTemplate`|Any string that contains `%1`|

The battery icon is inverted automatically in dark mode, on firmware versions 
that support it.

Setting both clock and battery level to the same placement and position is 
not supported, and the result will be neither showing.

No other customisation is available at this time.

If you have disabled the header and/or footer in the reading settings, the 
clock or battery may not show.

## Compatibility

NickelClock should be compatible with any Kobo device running a recent 4.x 
firmware release. It has currently been tested to work on firmware 4.33.

## Uninstall NickelClock

To uninstall NickelClock, simply delete the `uninstall` file from the
`.adds/nickelclock` directory, then restart your Kobo.

## FAQ

### NickelClock has disappeared, what happened?

NickelClock disables itself while Nickel starts, and is only enabled again about 
10 seconds later. This stops a faulty mod from causing a boot loop. If the Kobo is 
restarted or powered off during that time, NickelClock stays disabled. Install it 
again, and wait a little after each boot before restarting.

NickelClock also uninstalls itself, and removes its settings, if the `uninstall` 
file is missing from `.adds/nickelclock` when the Kobo starts.

### How does this differ from MiniClock/NanoClock?

NickelClock works in a fundamentally different way to MiniClock or NanoClock. 
They directly print to the screen wheras NickelClock creates a Widget that 
Kobo's software displays.

MiniClock and NanoClock are much more configurable than NickelClock is. If 
you want precise control over the positioning and appearance of your clock, 
NickelClock is probably not what you want to use.

MiniClock/NanoClock have known stability issues with newer devices, especially 
the Kobo Libra2. NickelClock should not have such stability issues.
