# Initialize

Note: It is not necessary to call the initialize function for each component on your device. If a component is requested, and it has not yet been initialized, the initialize function is called automatically.

However, in some instances, it may be best to call the initialize function before requesting a device. For instance, if you are setting up an interrupt on an I2C device and don't need to make a get or set request first, you can call the initialize function on startup.

## Calling initialize

```
favor(__component_query__).initialize(function(val) {
// val will return true on successful initialize or an error will be triggered
// this._component is the component the method was called on. 
});
```

