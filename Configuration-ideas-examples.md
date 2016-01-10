#Configuration ideas/examples

YAML?
```yaml
boot-time: 1000ms
slave:
  canid: 0x100
  mandatory: true
  configure: true
  profile:
    - 402
    - 401
  configuration:
    - 0x1200 sub=0x03 type=INT16 value=100
    - 0x6234 type=UNS32 value=0x12FF34FF
  od:
    my-control-word: 0x1234 type=UNS16
    my-status-word: 0x8435 type=INTEGER16
    my-actual-position:  0x1235 type=INTEGER32
    my-bits: 0x3333 type=UNS32
  rxpdo:
    - pdo: 1
      read-only: true
      mapping:
        - 0x6235 type=UNS16
          local: my-status-word
        - 0x1234 type=UNS32
          local: my-actual-position
  profile-402:
    control-word: my-control-word
    status-word: my-status-word
    desired-position: my-desired-position
  profile-401:
    my-bits:
      - bit: 0
        name: device-enable
      - bit: 3
        name: brake
      - bit: 5
      - bit: 7
...
```
The YAML above does the following:
- defines one slave at CAN ID 0x100, having 402 as the primary profile and 401 as secondary
- defines a device start configuration for several values (if sub= is not provided, it's assumed to be 0x00). These will be used to create a ConciseDCF stream
- defines the local object dictionary entries that we'll use later
- define the PDOs. Since it's read-only, the device will not be configured with the mappings, those are assumed to be in place. Only a corresponding local PDO is created. Otherwise, the PDO configuration and mapping is added to the device's DCF stream.

One other possibility is to use INI files. That will make it quite standard, but probably configuration will be a bit more complicated

```ini
[master]
boot_time = 1000ms
use_sync = false
sync_interval = 100us

[slave0]
canid = 0x100
heartbeat = 10ms
profile = 402 # the major profile of the slave
mandatory = true # define if slave mandatory or not
configure = true # define if we do slave configuration or not (if not we assume slave configuration already set)
numrxpdo = 4 # define the number of RxPDOs of the device that we'll use
numtxpdo = 4 # define the number of TxPDOs of the device that we'll use
staticpdo = false # do we have to configure the device side PDOs? If staticpdo=true device has the PDOs fixed

[slave0.configuration] # static drive configuration, OD entries with values
object=0x02893,0x00,INT32,0x253253
...

[slave0.rxpdo1] # RxPDO1 configuration (1 based)
transmit_type = EVENT # (other values are SYNC, SYNC1-NN)
interval = 1ms # the interval to be used, it's set on the master
mapcount = 2 # how many items we have
control_word=0x02893,0x00,INT32 # <local object> = <remote object>. local can be an alias? Arrays are assumed (device number is the sub-index)
0x5013=0x02893,0x00,INT8

[slave0.txpdo2] # TxPDO2 configuration (1 based)
... (same as above)

[slave0.pinmap] # pin mapping for slave0
brake_on=bit,out,0x2983,bit0 # looks kind of messy?

```