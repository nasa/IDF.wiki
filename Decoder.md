IDF includes basic support for all HID compliant joysticks. This includes simplistic mappings of common axes to the included CameraController, FlightController, and RoboticsController classes. However, due to the flexibility of the HID Joystick spec, not a lot is fixed. Thus, to help IDF users implement custom input mappings for any devices that are not explicitly implemented the decoder app has been included.

# Compiling
```bash
cd IDF/apps/decoder
make
```

# Running

When executed, the decoder app will emit a note about [Device Permissions](https://github.com/nasa/IDF/wiki/Device-Permissions). If you have a USB or Bluetooth device that is connected and fails to open, you probably need to broaden its permissions.

<img width="1064" height="1137" alt="decoder" src="https://github.com/user-attachments/assets/2c00d8a5-a31f-4af6-8f32-8dea5adb0e7b" />

Decoder displays a list of all connected HID-class USB or Bluetooth devices and their vendor and products IDs, serial and interface numbers and descriptions. This is all the relevant information for using any HID-class joystick with IDF via the HidGenericJoystick class.

After selecting a device, decoder will parse its HID Report Descriptor to build up a list of readable inputs, and will print this list along with the bit ranges for each input.

The user then presses the "Enter" key to start decoding. Decoder will continuously read, decode and print all button and axis values.