## Reading Error Status

### There are multiple ways to get the error statusand codes from the device:
1. Direct UART/USB command:
```C
    #define NNO_CMD_READ_ERROR_STATUS           CMD_KEY(0x04, 0x04, CMD1_READ,  0x00)
```
2. ISC WinForm SDK:
```C#
    Device.ReadErrorStatusAndCode();
```
&emsp;&emsp;&emsp;The error status and codes are refreshed in `Device.ErrStatus`.

3. iOS SDK:
```Objective-C
    NIRScanSDK *nano = [NIRScanSDK manager];
    NSData *errData = nano.NIRScanSDKdeviceStatus[NIRScanSDKKeyErrorStatus];
```
4. Android SDK:
```Java
    ISCNIRScanSDK.GetDeviceStatus();
```
&emsp;&emsp;&emsp;Register `mStatusReceiver` to get the device status and error status.
