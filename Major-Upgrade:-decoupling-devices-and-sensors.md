## Stephan's Solution
Treat each `devices.id` as a unique combination of device + sensor.  Create a new devices entry whenever the device + sensor combination is changed, and "move" the old device (with identical `devices.serial_number`) to a new `location` ("device nirvana") with `record_observations=FALSE`. 

### Database changes
### PermafrostDB (R-package) changes
### Behavioural Changes
### SensorDB Changes
### Microservices (PermafrostNet) changes

## Link table Solution
Add a new table (`devices_sensors`) that links the devices and sensors tables with a timestamp, similar to the behaviour of `devices_locations`

### Database changes
* Create new table `devices_sensors` with the following fields: 
  
|name|type|
|----|----|
|`id` |`UUID` |
|`timestamp`|`TIMESTAMP(6) WITH TIME ZONE`|
|`device_id`|`UUID`|
|`sensor_id` |`UUID`|

* Populate `devices_sensors`, linking all existing sensor-device combinations using `devices.acquired on` as the timestamp
* For all "human observation" sensors, use arbitrary early date as timestamp 
* Ensure there are no other devices that are missing timestamp
* Remove `sensors.device_id` foreign key?
* Update SQL statements used to create database to reflect changes
### PermafrostDB (R-package) changes
### Behavioural Changes
### SensorDB Changes
* Modify `Sensor` object
    * Remove any Java representation of the `sensors.device_id` field
        * Deal with any calls to `sensor.setDeviceId()` (
        * calls to `setDeviceId`
    * `getSensorsFromDeviceId` needs to accept a date as a second argument?
* Create new `DeviceSensor` object that looks like `DeviceLocation`
    * Create new method `createDeviceSensor` in `DbApiJdbc`
    * Create new method `getDeviceSensor` in `DbApiJdbc`.
    * Create new method `getDeviceSensorFromDeviceId` in `DbApiJdbc`
    * Create new method `getSensorFromDeviceSensor` in `DbApiJdbc`

* Change any SQL statements that JOIN `sensors` and `devices`
* Deal with the creation of new sensor-device combinations from a template
### Microservices (PermafrostNet) changes