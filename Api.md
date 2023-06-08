Clightd offers a bus interface at org.clightd.clightd that is splitted into various objects paths/interfaces.

## /org/clightd/clightd

### Properties

| Prop | OUT | OUT values | Writable | Const |
|-|:-:|-|:-:|-|
| Version | s | <ul><li>Clightd version</li></ul> | | ✔ |

## /org/clightd/clightd/[Backlight](https://github.com/FedeDP/Clightd/wiki/Backlight)

Note that this is the old version of the Backlight API, that now just acts as a router for the new [Backlight2](https://github.com/FedeDP/Clightd/wiki/Api#orgclightdclightdbacklight2) API.

### Methods

*Backlight Smooth struct*:  
* b -> isSmooth (true for smooth change)
* d -> smooth step (eg: 0.02)
* u -> smooth timeout: timeout for smoothing in ms

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| GetAll | s | <ul><li>Backlight interface for internal monitor (*Nullable*)</li></ul> | a(sd) | <ul><li>Array of struct with serialNumber and current backlight pct for each screen</li></ul> | | ✔ | ✔ | ✔ |
| SetAll | d(bdu)s | <ul><li>Target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| RaiseAll | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| LowerAll | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Internal laptop's screen interface (*Nullable*)</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| Get | s | <ul><li>Backlight serial</li></ul> | sd | <ul><li>Struct with serialNumber and current backlight pct for desired screen</li></ul> | | ✔ | ✔ | ✔ |
| Set | d(bdu)s | <ul><li>Target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| Raise | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| Lower | d(bdu)s | <ul><li>Relative to current backlight pct target pct</li><li>Backlight Smooth struct</li><li>Desired backlight serial</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |

**Note that passing an empty/NULL string as internal backlight interface parameter will make clightd use first device it finds (through libudev and ddcutil)!**

**For external monitors, you should use device Serial Number or I2C bus**, as found through:
```
sudo ddcutil detect
Display 1
I2C bus:             /dev/i2c-1
EDID synopsis:
Mfg id:           ACI
Model:            ASUS VX239
Serial number:    G2LMTJ006007
Manufacture year: 2016
EDID version:     1.3
VCP version:         2.1
```

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | sd | <ul><li>Backlight interface</li><li>New backlight level</li></ul> |

## /org/clightd/clightd/[Backlight2](https://github.com/FedeDP/Clightd/wiki/Backlight)

New version for Backlight interface; it has a main object path that acts as router to any screen (both internal and external) it found; moreover each screen has its own object path.  

### Methods

*Backlight2 Smooth struct*:  
* d -> smooth step (eg: 0.02, 0 to disable smoothing)
* u -> smooth timeout: timeout for smoothing in ms (0 to disable smoothing)

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Get | | | a(sd) | <ul><li>Array of struct with serialNumber and current backlight pct for each screen</li></ul> | | ✔ | ✔ | ✔ |
| Set | d(du) | <ul><li>Target pct</li><li>Backlight2 Smooth struct</li></ul> | | | ✔ | ✔ | ✔ | ✔ |
| Raise | d(du) | <ul><li>Relative to current backlight pct target pct</li><li>Backlight2 Smooth struct</li></ul> | | | ✔ | ✔ | ✔ | ✔ |
| Lower | d(du) | <ul><li>Relative to current backlight pct target pct</li><li>Backlight2 Smooth struct</li></ul> | | | ✔ | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | sd | <ul><li>Backlight interface</li><li>New backlight level</li></ul> |

Each screen API implements same interface described above, plus it exposes 2 properties:

### Properties

| Prop | OUT | OUT values | Writable | Const |
|-|:-:|-|:-:|-|
| Max | i | <ul><li>Max backlight level</li></ul> | | ✔ |
| Internal | b | <ul><li>True if internal screen, false otherwise</li></ul> | | ✔ |

## /org/clightd/clightd/[Gamma](https://github.com/FedeDP/Clightd/wiki/Gamma) 

### Methods

*Gamma Smooth struct*:  
* b -> isSmooth (true for smooth change)
* u -> smooth step (eg: 50)
* u -> smooth timeout: timeout for smoothing in ms

**Note that both ID and AUTH here below have different meaning for different plugins.** 
Be sure to check out also https://github.com/FedeDP/Clightd/wiki/Gamma.

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Get | ss | <ul><li>env ID</li><li>env AUTH</li></ul> | i | <ul><li>Current display gamma temp</li></ul> | | ✔ | ✔ | ✔ |
| Set | ssi(buu) | <ul><li>env ID</li><li>env AUTH</li><li>New gamma value</li><li>Gamma Smooth struct</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | si | <ul><li>Display</li><li>New temp</li></ul> |

## /org/clightd/clightd/[Sensor](https://github.com/FedeDP/Clightd/wiki/Sensors)

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Capture | sis | <ul><li>Sensor sysname(eg: Video0 for webcam) (*Nullable*)</li><li>Number of frames to be captured</li><li>Sensor settings string (*Nullable*)</li></ul> | sad | <ul><li>Sensor sysname captured</li><li>Array of frames' brightness in pct</li></ul> | ✔ | ✔ | ✔ | ✔ |
| IsAvailable | s | <ul><li>Sensor sysname(eg: Video0) to be checked. (*Nullable*)</li></ul> | sb | <ul><li>Sensor sysname found</li><li>True if any sensor could be found</li></ul> | | ✔ | ✔ | ✔ |

To know more about Sensor API and available settings strings, head to [Sensors](https://github.com/FedeDP/Clightd/wiki/Sensors) wiki page.

**Note that passing an empty/NULL string as device sysname will make clightd use first sensor device it finds (through libudev).**  

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | ss | <ul><li>Sensor's devpath</li><li>Action string, as received from udev. Eg: "add", "remove"</li></ul> |

*When a new sensor becomes available, a "Changed" signal is sent on both /org/clightd/clightd/Sensor and /org/clightd/clightd/Sensor/$SensorType object paths*.

## /org/clightd/clightd/[Dpms](https://github.com/FedeDP/Clightd/wiki/Dpms)

### Methods

**Note that both ID and AUTH here below have different meaning for different plugins.** 
Be sure to check out also https://github.com/FedeDP/Clightd/wiki/Dpms.

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Get | ss | <ul><li>env ID</li><li>env AUTH</li></ul> | i | <ul><li>Current dpms state</li></ul> | |✔ | ✔ | ✔ | 
| Set | ssi | <ul><li>env ID</li><li>env AUTH</li><li>New dpms state</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | si | <ul><li>Display</li><li>New DPMS level</li></ul> |

## /org/clightd/clightd/Idle

Idle interface is "client" based: you request a new Idle client, set required Client's properties, and then start it. 
When you are finished, you can stop it and destroy it.  
Note that caller is validated against desired client, ie: if you created Client0, you can only call methods and set properties on Client0. If you try on Client1, you will receive EPERM error.  
Only GetClient requires polkit auth because other calls are already restricted to dbus sender.  

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| GetClient | | | o | <ul><li>New Idle client's object path</li></ul> | ✔ | ✔ | ✔ | ✔ |
| DestroyClient | o | <ul><li>Client's to be destroyed</li></ul> | | | | ✔ | ✔ | ✔ |

## /org/clightd/clightd/Idle/ClientX

### Properties

| Prop | OUT | OUT values | Writable | Const |
|-|:-:|-|:-:|-|
| Timeout | u | <ul><li>Client's timeout in seconds</li></ul> | ✔ | |

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Start | | | | | | ✔ | ✔ | ✔ |
| Stop | | | | | | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Idle | b | <ul><li>New idle value for Client</li></ul> |

## /org/clightd/clightd/[Screen](https://github.com/FedeDP/Clightd/wiki/Screen)

Screen module offers an easy way to compute currently screen-emitted brightness.

### Methods

**Note that both ID and AUTH here below have different meaning for different plugins.** 
Be sure to check out also https://github.com/FedeDP/Clightd/wiki/Screen.

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| GetEmittedBrightness | ss | <ul><li>env ID</li><li>env AUTH</li></ul> | d | <ul><li>Current screen-emitted brightness, in pct</li></ul> | | ✔ | ✔ | ✔ |

## /org/clightd/clightd/KbdBacklight

KbdBacklight module offers an easy way to set keyboards backlight and stop timeout on all available keyboards.

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Get | | | a(sd) | <ul><li>Array of keyboard backlight id and pct</li></ul> | | ✔ | ✔ | ✔ |
| Set | d | <ul><li>New keyboard backlight in pct</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| GetTimeout | | | a(si) | <ul><li>Array of keyboard backlight id and timeout in seconds</li></ul> | | ✔ | ✔ | ✔ |
| SetTimeout | i | <ul><li>New keyboard timeout in seconds</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | sd | <ul><li>Keyboard backlight sysname</li><li>New backlight value</li></ul> |

## /org/clightd/clightd/KbdBacklight/$kbd_backlight

KbdBacklight object paths offer an easy way to set and retrieve keyboard backlight and stop timeout on specific keyboard.

### Methods

| Method | IN | IN values | OUT | OUT values | Polkit restricted | Xorg | Wayland | tty |
|-|:-:|-|:-:|-|:-:|-|:-:|-|
| Set | d | <ul><li>New keyboard backlight in pct</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| Get | | | d | <ul><li>Keyboard backlight in pct</li></ul> | | ✔ | ✔ | ✔ |
| SetTimeout | i | <ul><li>New keyboard timeout in seconds</li></ul> | b | <ul><li>True if no error happens</li></ul> | ✔ | ✔ | ✔ | ✔ |
| GetTimeout | | | i | <ul><li>Keyboard timeout in seconds</li></ul> | | ✔ | ✔ | ✔ |

### Signals

| Sig | OUT | OUT values |
|-|:-:|-|
| Changed | d | <ul><li>New backlight value</li></ul> |