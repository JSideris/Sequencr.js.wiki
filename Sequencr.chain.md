## Sequencr.chain(callbacks, timeout)
### Description
Calls a chain of functions in order, separated by timeouts (defined by the `timeout` argument). `Sequencr.chain` is non-breaking, and the first callback in the `callbacks` array won't be executed until after the first timeout. If an `onCompleted` callback is required, set it as the last element of the `callbacks` array. Replaces the all-too-common callback hell as this:

```javascript
setTimeout(function(timeout)
{
    function1();
    setTimeout(function(timeout)
    {
        function2();
        setTimeout(function(timeout)
        {
            function3();
        }, timeout, timeout)
    }, timeout, timeout)
}, 10, 10);
```

becomes this:

```javascript
Sequencr.chain([function1, function2, function3], 10);
```

### Arguments:
**callbacks:** An array of functions to be called one at a time. Functions should not accept parameters.

**timeout:** Optional (default=1). The timeout in ms between each function call. This can be an integer, or a function that returns an integer.
### Examples
**Basic Usage**

```javascript
Sequencr.chain([function1, function2, function3], 10);
```

When you use the above code, the following things happen:

1. `Sequencr.chain` is non-breaking, so the rest of your code will continue running as normal.
2. After 10ms, `function1` is called.
3. After another 10ms, `function2` is called.
4. After another 10ms, `function3` is called.

**Passing Parameters**

To pass parameters (for instance, `function2(a, b, c)`), use anonymous functions.

```javascript
Sequencr.chain([function1, function()
{
    function2(a, b, c);
}, function3], 10);
```

**Preserving Scope**

To preserve scope use JavaScript's built-in `apply` function. Otherwise `this` will refer to `Sequencr` itself. 

```javascript
Sequencr.chain.apply(this, [[function1, function2, function3], 10]);
```