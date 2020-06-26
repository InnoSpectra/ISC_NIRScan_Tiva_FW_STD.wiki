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


***

## Error status and codes constructor
The following codes show the error status and codes constructor:
```C
#define MAX_BLE_PKT_SIZE 20
#define RESERVED_SIZE    (MAX_BLE_PKT_SIZE - 4 - NNO_error_code_max -1)	/* -1 because ble uses two bytes */

typedef struct
{
    uint32_t status;
    NNO_error_codes_struct errorCodes;
} NNO_error_status_struct; // Size of struct should not exceed MTU size for BLE

typedef struct
{
    int8_t scan;
    int8_t adc;
    int8_t sd;
    int8_t eeprom;
    int16_t ble;
    int8_t spec_lib;
    int8_t hw;
    int8_t tmp;
    int8_t hdc;
    int8_t battery;
    int8_t memory;
    int8_t uart;
    int8_t system;
    int8_t reserved[RESERVED_SIZE];	// Future use
} NNO_error_codes_struct;
```