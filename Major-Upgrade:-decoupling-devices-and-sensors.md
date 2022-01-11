## Stephan's Solution
Treat each `devices.id` as a unique combination of device + sensor.  Create a new devices entry whenever the device + sensor combination is changed, and "move" the old device (with identical `devices.serial_number`) to a new `location` ("device nirvana") with `record_observations=FALSE`. 

### Database changes
### PermafrostDB (R-package) changes
### Behavioural Changes
### SensorDB Changes
### Microservices (permafrostnet) changes

## Link table Solution
Add a new table (`devices_sensors`) that links the devices and sensors tables with a timestamp, similar to the behaviour of `devices_locations`

### Database changes
### PermafrostDB (R-package) changes
### Behavioural Changes
### SensorDB Changes
### Microservices (permafrostnet) changes