## All
All versions of TG-Gui have at least two dependencies, some may require more steps.
- TG-Gui core ([here](https://github.com/TG-Techie/TG-Gui-Core))
- TG-Gui standard library 

The standard library is what bridges the gap between TG-Gui and the platform your app is running on, this allows TG-Gui to use native widgets. Because of this, you'll need to install the standard library for your platform.

- CircuitPython: [https://github.com/TG-Techie/TG-Gui-Std-CircuitPython](https://github.com/TG-Techie/TG-Gui-Std-CircuitPython)
- macOS: Not Implemented
- Linux: Not Implemented
- Windows: Not Implemented

## CircuitPython
CircuitPython devices require an additional step, any given board needs a 'driver' to make calls to hardware and setup the root of the widget tree. there is a pre-written driver for the Adafruit PyPortal on Github [here](https://github.com/TG-Techie/TG-Gui-PyPortal).

If your board does not have a 'driver' yet you can either adapt an existing one or see [setting up a new device]()

## macOS/Linux
Not yet implemented!
```shell
pip install TG-Gui
```

## Windows
Not yet implemented!
```shell
pip install TG-Gui
```