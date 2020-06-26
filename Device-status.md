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
## Device status constructor
The following codes show the device status constructor:
```C
typedef enum
{
    NNO_device_status_tiva,
    NNO_device_status_scan_in_progress,
    NNO_device_status_ble_stack,
    NNO_device_status_ble_active,
    NNO_device_status_scan_interpreting,
    NNO_device_status_scan_button_pressed,
    NNO_device_status_battery_in_charge,
    NNO_device_status_max
} NNO_device_status_type;        // the order of enums should match the error code order above
```
### Device status definition
```C
/************ Device Status Definitions ***************/
// TIVA status = 0 - ERROR, 1 - NORMAL
// Other status = 0 - NORMAL, 1 - ERROR
#define NNO_STATUS_TIVA                             0x00000001
#define NNO_STATUS_SCAN_IN_PROGRESS                 0x00000002
#define NNO_STATUS_SD_CARD_PRESENT                  0x00000004
#define NNO_STATUS_SD_CARD_OPER_IN_PROG             0x00000008
#define NNO_STATUS_BLE_STACK_OPEN                   0x00000010
#define NNO_STATUS_ACTIVE_BLE_CONNECTION            0x00000020
#define NNO_STATUS_SCAN_INTERPRET_IN_PROGRESS       0x00000040
#define NNO_STATUS_SCAN_BUTTON_PRESSED              0x00000080
#define NNO_STATUS_BATTERY_IN_CHARGE                0x00000100
#define NNO_STATUS_MAX                              NNO_STATUS_BATTERY_IN_CHARGE
```

*** You can get these definition above from the header file - [NNOStatusDefs.h](https://github.com/InnoSpectra/ISC_NIRScan_iOS/blob/master/ISC%20NIRScan/Common/include/NNOStatusDefs.h).

*** Parser examples could be found in ISC's SDK:

[Winform SDK](https://github.com/InnoSpectra/ISC_NIRScan_Win_Winform_GUI)

[iOS SDK](https://github.com/InnoSpectra/ISC_NIRScan_iOS)

[Android SDK](https://github.com/InnoSpectra/ISC_NIRScan_Android)