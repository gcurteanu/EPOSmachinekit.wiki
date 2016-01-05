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

