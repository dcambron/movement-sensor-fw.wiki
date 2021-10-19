# BLE Connection Procedure

1. Discover devices and connect to the one named "HB_BLE_TERMINAL"
2. Discover the ICS Service with a TX and and RX Characteristic

`/** \brief IoT IDK Service UUID */`
`#define ICS_SERVICE_UUID                { 0x24, 0xdc, 0x0e, 0x6e, 0x01, 0x40, \`
                                          `0xca, 0x9e, 0xe5, 0xa9, 0xa3, 0x00, \`
                                          `0xb5, 0xf3, 0x93, 0xe0 }`

`/** \brief IoT IDK Service TX Characteristic UUID */`
`#define ICS_TX_CHARACTERISTIC_UUID      { 0x24, 0xdc, 0x0e, 0x6e, 0x02, 0x40, \`
                                          `0xca, 0x9e, 0xe5, 0xa9, 0xa3, 0x00, \`
                                          `0xb6, 0xf3, 0x93, 0xe0 }`

`/** \brief IoT IDK Service RX Characteristic UUID */`
`#define ICS_RX_CHARACTERISTIC_UUID      { 0x24, 0xdc, 0x0e, 0x6e, 0x03, 0x40, \`
                                          `0xca, 0x9e, 0xe5, 0xa9, 0xa3, 0x00, \`
                                          `0xb7, 0xf3, 0x93, 0xe0 }`

# Command / Response Structure

All BLE communication is done through a command/response structure with the TX and RX characteristic.  The Central Device (ie, a phone running an App), should Send a command through a BLE Write to the RX characteristic, and listen to notifications on the TX cahracteristic for a response.

All command and responses are text based with ASCII encoding.

Each command will start with a letter and then "/". This helps us keep track of when command goes with which response packet. Each command needs to be sent with a different starting letter than the previous command. Each response packet will start with a parrot of the starting letter of the corresponding command packet followed by "/"

## Command Listing

Note that each command will be listed below with a starting "A/". This "A" is just an example starting letter. All upper or lowercase letters can be used.

A/AO/O    Command to get the next log page. Response Format is A/<log index>,<timestamp>,<Event code> . Each time you send this command, the log page in the response will be incremented by 1.  Such that if the size of the log is 600 entries, then you need to send this command and get the response 600 times. to download all of the data.

Event Codes:
define LOGGER_EVT_MOVEMENT_DETECTED (0)
define LOGGER_EVT_LIGHTS_ON (1)
define LOGGER_EVT_LIGHTS_OFF (2)

A/AO/G    Command to read the size of the log, get current timestamp, and get lux threshold.  Response format:  A/<number of log pages>,<current timestamp>,<current lux threshold>

A/AO/A    Clear the log.  Response: A/OK
A/AO/PROP760  Command to set the lux threshold to the number that appears after PROP.  IN this case, it would set the lux threshold to 760 lux.  Responds with "A/OK"

# App Behavior

An App is included in this repository to facilitate downloading data from the device.  The App:
1. Searches for and connects to the devices
2. Provides a 'download' button which downloads the logs from the devices and saves them to a file on your phone
3. Upon Connection, does the A/AO/G command and displays the size of the log and the current timestamp.



