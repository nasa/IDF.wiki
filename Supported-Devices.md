# Game Controllers
* [Xbox 360](https://www.amazon.com/Xbox-360-Wireless-Controller-Packaging-Black/dp/B073WJCQGT?th=1) by Microsoft
* [Xbox One S Controller (model 1708)](https://www.amazon.com/Microsoft-Xbox-One-Wireless-Controller-Packing/dp/B077YLDC5N/) by Microsoft, [Disambiguation](https://en.wikipedia.org/wiki/Xbox_Wireless_Controller#Summary)
* [Dualshock 3](https://www.amazon.com/PlayStation-Dualshock-Wireless-Controller-Black-3/dp/B0015AARJI) (PlayStation 3) by Sony Interactive Entertainment
* [DualShock 4](https://www.amazon.com/DualShock-Wireless-Controller-PlayStation-Black-4/dp/B01LWVX2RG) (PlayStation 4) by Sony Interactive Entertainment
* [Gamepad Pro](https://www.amazon.com/Kensington-Gravis-Gamepad-Pro-USB/dp/B00000K4TQ) by Kensington/Gravis

# Joysticks
* [Extreme 3D Pro](https://www.logitechg.com/en-us/products/gamepads/extreme-3d-pro-joystick.html) by Logitech
* [WingMan Extreme](https://www.amazon.com/Logitech-WingMan-Extreme-Digital-3D-Joystick/dp/B0000541CJ) by Logitech
* [Saitek Pro Flight X52 Flight System](https://www.amazon.com/Logitech-X52-Flight-Control-System/dp/B07QYQVQFS/) by Logitech
* [Saitek Pro X56 Rhino HOTAS](https://www.amazon.com/Saitek-Flight-Controller-SCB432210002-01/dp/B01CZTSS3O/) by Logitech (Dual USB devices require custom ~/.idf/config.py to use in conjuction)
* One of the [F.L.Y. models](https://www.amazon.com/Mad-Catz-F-L-Y-5-Stick-PC/dp/B001EYU1VO) by Mad Catz (not sure if it's the one in the link)
* [Hotas Warthog](https://www.thrustmaster.com/en-us/products/hotas-warthog-flight-stick/) by ThrustMaster *joystick only
* [T.16000M FCS](https://www.thrustmaster.com/en-us/products/t-16000m-fcs/) by ThrustMaster *joystick only, with considerations for hand-mode switch
* A couple of custom models by CH Products
* Generic Support for all HID Joysticks, see wiki page [Generic HID Joystick Support](../Generic-HID-Joystick-Support)

# Mice
* [SpaceNavigator](https://www.amazon.com/3Dconnexion-3DX-700028-SpaceNavigator-3D-Mouse/dp/B000LB7G00) by 3dconnexion
* [SpaceExplorer](https://www.amazon.com/connexion-SpaceExplorer-Navigation-Interface-3DX-700026/dp/B000LB5IXC) by 3dconnexion
* [SpaceMouse Pro](https://www.3dconnexion.com/spacemouse_pro/en/) by 3dconnexion

# Hand Controllers
* The THC/RHC pair used in Orion

# Foot Pedals
* [Pro Pedals](http://www.chproducts.com/Pro-Pedals-v13-d-716.html) by CH Products
* [Pro Flight Rudder Pedals](https://www.saitek.com/uk/prod-bak/pedals.html) by Saitek

# Keyboards
Keyboards that adhere to the HID spec for USB keyboards (see [here](https://www.usb.org/sites/default/files/hid1_11.pdf) and [here](https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf)). While IDF maintains a [list](https://github.com/nasa/IDF/blob/master/source/idf/UsbDevice.cpp#L32) of vendor and product IDs for supported devices, that didn't seem feasible for something as prolific as keyboards, so you must provide that information to `UsbKeyboard`'s [constructor](https://github.com/nasa/IDF/blob/master/include/idf/UsbKeyboard.hh#L32) for now. You can obtain the IDs via the [[HID Scanner]]. See [[Mapping a Keyboard]] for more information.

# Generic HID support
as of V1.3 IDF includes basic support for all HID joysticks. For more information, see [Generic HID Joystick Support](../Generic-HID-Joystick-Support)

# Unsupported Devices
* Xbox controllers by 3rd-party manufacturer Performance Designed Products (USB Vendor ID 0x0E6F) do not identify themselves as Human Interface Devices and cannot be seen by IDF
* Xbox One Wireless controller model 1537 (ie Launch models), and model 1697 (2015 update) do not identify themselves as Human Interface Devices. See Summary table on Wikipedia for ways to tell models apart cosmetically: https://en.wikipedia.org/wiki/Xbox_Wireless_Controller#Summary Otherwise will need to open the battery compartment to find the model number