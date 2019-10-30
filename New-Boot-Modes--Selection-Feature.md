From ISC Tiva FW version **V2.3.2 or beyond**, we have added a **boot mode selection feature added by ISC**.

The boot modes selection feature allows device to boot-up into specific mode when it can’t be accessed into general mode due to unreadable coefficients or config values in device.

**The following instructions give you the steps to access into different modes and details about each boot-up behavior.**

1. The device should be set to off at beginning. Press the button and hold on first, then turn on the device. At this time, all of LEDs would flash about 5 seconds, which means that you are ready to select the boot mode.
2. Keep holding the button until the device gets into the mode you want, which could be selected depending on the time from you pressed the button:

* **5s < Time < 10s (Green LED flashing only):** This mode would apply golden “Column 1” config then turn the device on, the saved configs in the device would not be changed.

* **10s < Time < 15s (Green and blue LEDs flashing)**: This mode would have the Tiva get into DFU mode, the saved configs would not be changed.

* **Time > 15s (Green, blue, and yellow LEDs flashing)**: This mode would clear all configs in the device and write factory “Column 1” and “Hadamard 1” configs into device. The “Column 1” config would be set as default config.

3. Once you release the button with selected mode, the LEDs would stay “on”, where the lighted LEDs match the selected mode in step 2. Please push the button again so the LEDs would flash for 3 times to notify you that the action has been taken.