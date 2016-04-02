# SPI

To communicate components connected via the SPI protocol use the the common entries for 
communicating with favor components.

SPI has some unique properties described below. The details can be found in the datasheet for the component
you are interacting with.

## Get, Set, Init optional object or array of objects

SPI methods are quite simple and need only a 'val' or 'formatInput' property.

### val optional 

The val takes any valid data type, the val will be put into a buffer before being sent to the component. 

See the component datasheet for the values to send to the component

### formatInput optional function

The format input property requires a function and returns a value. 

In favor, you do not have to return your input as a buffer, favor will convert your input to buffer before
sending it to the devices. 