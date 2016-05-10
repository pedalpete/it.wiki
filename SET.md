## Setting values on components

The `set` method is quite simple, it takes two parameters.
* The value to pass to the component
* The callback to call after setting the value

```
favor(_query_).set(_value_, function(val) {
   // val is the value that was passed in to the set method
   // `this` is the favor object
   // this._component is the component retrieved by the query
});
```

The callback supplied to the `set` method will be called once for each sensor found to match the query.
[![Hello-world - Turn on LEDS](https://img.youtube.com/vi/bHKyFJ41amA/0.jpg)](https://www.youtube.com/watch?v=bHKyFJ41amA)
