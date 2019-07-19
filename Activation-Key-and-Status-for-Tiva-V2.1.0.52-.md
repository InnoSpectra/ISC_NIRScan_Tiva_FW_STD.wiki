From ISC Tiva FW version **V2.1.0.52 and beyond**, we have added a **function lock for the new functions added by ISC**.

The original TI's functions by USB/UART are kept, some functions if you originally access by Bluetooth "GATT Command Service (0x53455202-444C-5020-4E49-52204E616E6F)" might have different data format with USB/UART interfaces.

If your devices were not activated and using ISC Tiva V2.1.0.52+ for those new functions, those API's return false, but you could always use your devices with all the original TI's command sets.

**The activation API's for USB/UART are listed below:**
1. NNO_CMD_SET_ACTIVATION_KEY, CMD_KEY(0x00, 0x80, CMD1_WRITE, 0x0C): Write a 12-bytes activation key. Return true if the key is valid and device will be unlocked for the new functions right away, otherwise return false. 
2. NNO_CMD_GET_ACTIVATION_RESULT, CMD_KEY(0x00, 0x81, CMD1_READ,  0x01): Return one byte bool value for the device activation status.

**The activation API's for Bluetooth are listed below:**
1. Write 12-bytes activation key to Characteristic UUID (0x43484130-444C-5020-4E49-52204E616E6F) and return activation result by Notify with Characteristic UUID (0x43484131-444C-5020-4E49-52204E616E6F) 
2. Read activation status by reading Characteristic UUID (0x43484130-444C-5020-4E49-52204E616E6F) and returning one byte bool value for the device activation status.

**Please check with our Salesman for your device activation key to unlock the additional functions.**

