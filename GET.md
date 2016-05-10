## Getting data from sensors

The get method is quite simple
```
favor(_query_).get(function(val) {
   // val = the value returned from the sensor
   // this is the favor object
   // this._component is the sensor retrieved from the query
});
```

The callback supplied to the `get` method will be called once for each sensor found to match the query. 

[![Getting values from Sensors with Favor](https://img.youtube.com/vi/ujHa-I3ZRUM/0.jpg)](https://www.youtube.com/watch?v=ujHa-I3ZRUM)