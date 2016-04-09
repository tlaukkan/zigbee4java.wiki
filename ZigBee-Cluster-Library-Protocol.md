# Home Automation 0x0104

Home Automation ZigBee cluster library protocol description is used to code generate command serialization classes.

## IAS Zone 0x0500

### Received Commands

#### Zone Enroll Response 0x00
0. Enroll response code    : 8-bit enumeration
1. Zone ID                 : Unsigned 8-bit integer

### Generated Commands

#### Zone Status Change Notification 0x00
0. Zone Status             : 16-bit enumeration
1. Extended Status         : 8-bit enumeration

#### Zone Enroll Request Command 0x01
0. Zone Type               : 16-bit enumeration
1. Manufacturer Code       : Unsigned 16-bit integer
