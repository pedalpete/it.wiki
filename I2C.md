# I2C
To communicate components connected to the i2c protocol use the the common entries for 
communicating with favor components.

I2C has some unique properties described below. The details can be found in the datasheet for the component
you are interacting with.

## i2c-bus string required

The i2c-bus entries is provided at the root level of your config file, not on a per-component basis.

The default location for most linux devices is `/dev/i2csomething` if you are using this location, the i2c-bus entry 
can be left blank. 

## init optional object || array of objects

Init is automatically called only the first time a get or set method is called on this component. 

This method cannot be called directly from your business logic at the moment (if you would like that capability, please
let me know and it can be added in)

The init is used if the component needs to be initialized or callibrated. 

The init object, or objects in the init array are constructed using the same structure as get and set (see below)

## get & set optional object || array of objects

A get, set or both need to be provided in order to interact with the component. 
Get is used to request data from the component, while set is used to send data to the component. 

### type required 'read' || 'write'

The type defines if the command is read or write based. 

Though it would seem a 'get' request would always be 'read' and a set request would always be 'write', 
that may not always be the case, so at the moment, a type is required. This may be revisited at a later date.

### cmd required hex

the cmd is the command to be written to the register.

