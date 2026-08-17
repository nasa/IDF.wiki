# Generic HID Joystick Support
Starting with v1.3 basic support for all Joysticks that comply with the HID protocol has been added. This means that IDF can now be used with any HID Joystick that is not explicitly implemented in IDF. In orer to facilitate this a [decoder]() app has also been added to IDF in order to open a device, parse its HID Report Descriptor, and generate a list of inputs and display their raw values. From there, users can create a custom IDF config python script or C++ class that will map inputs as desired. See the included example Trick Sim SIM_python_generic, and more specifically, the included [python IDF config](https://github.com/nasa/IDF/blob/master/3rdParty/trick/examples/SIM_python_generic/RUN_test/generic_hc_config.py).

## HID Report Descriptor
The HID protocol requires that devices provide a Report Descriptor detailing the various data "reports" that a device can generate and receive. Many modern Joysticks and gamepads include vendor specific functions that go beyond the basic abilities of an game peripheral (eg LEDs, programmable macros, etc) IDF does not support any of these additional vendor functions, instead focusing on just the basics. This in done via the [HidDevice](../blob/master/source/idf/HidDevice.cpp), [GenericJoystick](../blob/master/source/idf/GenericJoystick.cpp), and [HidGenericJoystick](../blob/master/source/idf/HidGenericJoystick.cpp) classes.

## HidDevice class
Handles the work of connecting to an HID device, uses `HidDecoder` class to get available inputs, and reads data from device.

## GenericJoystick class
Defines common inputs available on Joysticks, including
* forwardBackwardPivot
* leftRightPivot
* forwardBackwardTranslation
* leftRightTranslation
* twist (Z or Rz axis, not formally establish and left up to vendor)
* trigger (assumed to be first button of Report Descriptor, but not necessarilly true)
* buttons (C++ vector of all buttons)
* slider (usually throttle)
* wheel (a mouse wheel, some sticks just implement wheel up/down as buttons)
* hat (8-way)

A few bools are also declared for convenience to check existence of certain axes and use them appropriately. This is left up to users.

`const getButton(const int)` method is defined to give user an simple mechanism to get a specific button, rather than exposing a vector.

Note!!! Not all joysticks have all of these inputs. Any inputs that don't exist on the actual device should just always have a value of 0.

## HidGenericJoystick

This is the class users should actually instantiate to create their Controller and map inputs to Controller outputs.