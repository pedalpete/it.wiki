There are going to be special cases for working with specific chips that may not fall into the simple way Favor works with sensors and components.

## Linked Components
A linked component is a sensor or device which may have multiple different data-types or controls associated with it. For example, a single sensor that returns both the temperature and humidity.

For these instances, Favor provides a 'link' type component.

### Link type

Linked components expect a config file entry with the type `link`.

#### Example
``` 
{type: 'link', name: 'HiH-6130', interface: 'i2c', address: 0x27, get: {
    type: 'write', cmd: 0, val: new Buffer(4)}, formatOutput: function(buf) {
      // create an object with the values to return
      return {
        humidity: // calc humidity
        temperature: // calc temperature
      };
    }
},
```

Then create the entry which will be queried by Favor

```
{type: 'temperature', link: 'HiH-6130', returnAs: 'temperature'},
{type: 'humidity', link: 'HiH-6130', returnAs: 'humidity}
```

#### Querying linked components

Using the above example, Favor can get the temperature and humidity using the consistent Favor api

```
$$('temperature').get(function(val) { 
   // this will return the temperature
});
```