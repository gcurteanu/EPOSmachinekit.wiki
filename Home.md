
***
Welcome to the EPOSmachinekit wiki!

#Future state / ideas:

## Functionality

* Add support for checking the device type (we already get that from the 302 boot) to determine the supported device profile
* Add support for 401, this should be relatively simple since it's just bit-level GPIO in the simplest form and that is already implemented in the EPOS control

The component should be able a number of devices, being limited only by the available bus bandwidth. For example, it should be possible to control 3 402 devices for positioning, 1 402 for a spindle, and 2-3 401s for GPIO. Pins should be created according to the device profile/use in different namespaces.

One example:
- cia402.<deviceno>.position-cmd
- ...
- cia401.<deviceno>.pin-14-in
- ....

Device number should be the device ordinal in the configuration, and a specific device can support various profiles (one being the major one, rest needing to be specified directly)

## Configuration

Configuration should be overhauled. The configuration for the component should meet the following criteria:
- human readable. The user should be able to read it / edit it directly without relying on an external tool.
- able to specify all the required configuration for the devices
  + Object Dictionary writes with specific values, that will be converted into a ConciseDCF stream for the boot
  + PDO configuration for the device, being able to specify the PDO parameters and mapping, and do so keeping in mind the correlation between the slave and the master

For the PDOs, there can be devices with fixed PDO mapping setups on the device, and the configuration should account for this (defining the slave PDOs as read-only). In that case, only the master PDOs shall be created matching the slave's PDOs
The PDOs should be defined pointing to local process variables on the manager side, which means we should be able to dynamically create the OD entries required. Since index creation is a bit complicated at this point, we can fix the indexes (provide a pre-defined set), and then create sub-indexes for each device/use as described in the configuration

[Configuration ideas/examples]