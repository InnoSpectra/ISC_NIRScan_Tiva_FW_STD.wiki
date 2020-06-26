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
### Error status definition
The error status is given by the first four bytes (uint32_t) of data payload:
```C
/************ 		Error Status Defintions *****************/
#define NNO_ERROR_SCAN                              0x00000001
#define NNO_ERROR_ADC                               0x00000002
#define NNO_ERROR_SD_CARD                           0x00000004  // Not used by ISC's FW
#define NNO_ERROR_EEPROM                            0x00000008
#define NNO_ERROR_BLE                               0x00000010
#define NNO_ERROR_SPEC_LIB                          0x00000020
#define NNO_ERROR_HW                                0x00000040
#define NNO_ERROR_TMP006                            0x00000080  // Not used by ISC's FW
#define NNO_ERROR_HDC1000                           0x00000100
#define NNO_ERROR_BATTERY_EMPTY                     0x00000200
#define NNO_ERROR_INSUFFICIENT_MEMORY               0x00000400
#define NNO_ERROR_UART                              0x00000800
#define NNO_ERROR_SYSTEM                            0x00001000
#define NNO_ERROR_MAX                               NNO_ERROR_SYSTEM
```