From ISC Tiva FW version **V2.3.2 or beyond**, we have added a **boot mode selection features added by ISC**.

The boot modes selection feature allows device to boot-up into specific mode when it can’t be accessed into general mode due to unreadable coefficients or config values in device.

**The following instructions give you the steps to access into different modes and details about each boot-up behavior.**

<ol>
<li>The device should be set to off at beginning. Press the button and hold on first, the turn on the device. At this time, all of LEDs would be flashing about 5 seconds, which means that you are able to select the boot mode.</li>
<li>Hold the button until the device get into the mode you want, which could be selected depending on the time from you pressed the button:
<ul>
<li><br>5s < Time < 10 s (Green LED flashing only)</br>: This mode would apply golden “Column 1” config then turn the device on, the saved configs in the device would not be changed.</li>

<li>**10s < Time < 15s (Green and blue LEDs flashing)**: This mode would have the Tiva get into DFU mode, the saved configs would not be changed.</li>

<li>**Time > 15s (Green, blue, and yellow LEDs flashing)**: This mode would clear all configs in device and write factory “Column 1” and “Hadamard 1” configs into device. The “Column 1” config would be set as default config.</li>
</ul>
</li>
<li>Once you release the button with selected mode, the LEDs would stay “on” that matches the selected mode. Please push the button again to take action so the LEDs would flash for 3 times then set to the selected mode.</li>
</ol>