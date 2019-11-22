Using multiple input devices in FUSEE is pretty easy. So far FUSEE supports 
* almost all kind of Gamepads (including XInput-devices, e.g. the XBOX 360 Gamepad).

Other devices like Kinnect, space mouse or Leap Motion are yet to be implemented but we are confident, that we will be able to support these devices very soon.

In order to use any input device other than your keyboard or your mouse you have to call <br>
`Input.Instance.InitializeDevices();`
in your `Init();` - Function. <br>
By doing so, FUSEE initializes all input devices and makes them available for further operations. <br>

After initializing the devices, you can adress them  like this:
`InputDevice _inputDevice = Input.Instance.Devices[int index];` <br>
The indices and the coresponding device names are written to your debugging console when initializing the devices.<br><br>
Now that you have created your input device you have access to a set of standard input-functions like
* `_inputDevice.getAxis(String axis)` where `axis` can be `horizontal` or `vertical` <br>
Returns a float value representing the x(horizontal)- and y(vertical)-position of the input device.
* `_inputDevice.getPressedButton()` writes the index of the currently pressed button to the debugging console
* `_inputDevice.isButtonDown(int index)` returns `true` if the button at the specified index is pressed in the current and `false` if not.
* `_inputDevice.isButtonPressed(int index)` returns `true` if the button at the specified index is held down for more than one frame and `false` if not.
* `_inputDevice.getButtonCount()` gives information about the amount of buttons on your input device by returning an integer value.
* `_inputDevice.getCategory()` writes the device name to the debugging console