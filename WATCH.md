## Watching Sensors

Watching for values from sensors is fairly simple. The Watch method takes a single function as it's only parameter.

It is recommended to **not** use an anonymous function as they cannot be removed from the watch.

### Watch a sensor
```
function namedFunction(val) {
    // val is the value returned from the sensor
    // `this` is the favor object
    // this._component is the component returned from the query
}
favor(_query_).watch(namedFunction);
```

The function passed into the callback will be called for each component or sensor which matches the query.

### Stop watching a sensor
Continuing with the example above, you can remove a watch by passing the named function into the `removeWatch` callback

```
favor(_query_).removeWatch(namedFunction);
```

The `removeWatch` does not return any value.

[![Watching Sensors with Favor](https://img.youtube.com/vi/TNrHAl5VF0/0.jpg)](https://www.youtube.com/watch?v=TNrHAl5VF0)