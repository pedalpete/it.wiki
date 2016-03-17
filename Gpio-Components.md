# GPIO Components

GPIO is usually the simplest way of working with devices. 

Each GPIO connected device will need to have the common values set the following details in the favor config file.

* direction - is the component sending or receiving data. Options are 'in', 'out', 'high', 'low'.
** an led is 'out', a signal (voltage) is sent to the led to turn it on. 
** a temperature sensor would be 'in'. It sends data to your device.
* address - often referred to as the pin number. This is the pin on your device which the component is plugged in to. 
** note, some raspberry-pi libraries and guides use a strange 'pin mapping' where they refer to pins in order rather than the number they are referred to by the operating system. Favor does not use any of this special 'pin mapping'.
** here is an [example raspberry pi header](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated-2700x900.png). Ignore the consecutive numbers, use the GPIO-x numbers.