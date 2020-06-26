## Reading Device Status

### There are multiple ways to get the device status from the device:
1. UART/USB command:
```C
    #define NNO_CMD_READ_DEVICE_STATUS           CMD_KEY(0x04, 0x03, CMD1_READ,  0x00)
```
2. BLE service

&emsp;&emsp;&emsp;Read from `GATT General Information Service, Characteristic UUID 0x43484103-444C-5020-4E49-52204E616E6F`

3. ISC WinForm SDK:
```C#
    Device.ReadDeviceStatus();
```
&emsp;&emsp;&emsp;The error status and codes are refreshed in `Device.DeviceStatus`.

4. iOS SDK:
```Objective-C
    NIRScanSDK *nano = [NIRScanSDK manager];
    NSData *statusData = nano.NIRScanSDKdeviceStatus[NIRScanSDKKeyDeviceStatus];
```
5. Android SDK:
```Java
    ISCNIRScanSDK.GetDeviceStatus();
```
&emsp;&emsp;&emsp;Register `mStatusReceiver` to get the device status and error status.


***
