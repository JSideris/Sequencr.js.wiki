Please don't forget to check out the [project page](http://jsideris.github.io/Sequencr.js/) for this library.

Sequencr.js is a super-light-weight library that allows you to easily and neatly chain function calls together with timeouts in between, or set timeouts between iterations of a loop.

There are currently three helpers in this library: 

**Sequencr.chain** - chains functions together with timeouts in-between

**Sequencr.for** - a for loop with timeouts

**Sequencr.do** - a do loop with timeouts (great for game update loops)

Of course, the callbacks are still asynchronous (non-blocking) as the inner working mechanism is setTimeout. 

Sequencr.js preserves scope, but if you want to ensure that the scope is 'this', you will need to call Sequencr functions using JavaScript's built-in `call` or `apply` functions. Also supports parameters, but you'll need to wrap your functions in anonymous functions. See below for examples for advanced usage.

## Contribute + Licensing

I created this library to use in some of my own projects but thought it would be useful to a lot of other people who may be frustrated with JavaScript's lack of a clean way to do sleeping/yielding. This is obviously a fairly simple library and it's free to use under the MIT license in whatever you need it for. If you'd like to say "thank you", [buy me a coffee](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=XFMC6SQEDWU9W).

I'd like to continue updating this library and adding new features and functionality. Please feel free to request features to josh.sideris@gmail.com or submit changes to the code.

While the code is free to use, this wiki is subject to copyright.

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

## Sequencr.for(startInclusive, endExclusive, callback, timeout, onCompleted)
### Description
Calls a function (callback) as if it was the body of a for loop, and adds a timeout (defined by the `timeout` argument) between each iteration. A timeout will occur before the first iteration. If JavaScript had a sleep function, Sequencr.for might look something like this:

```javascript
for(var i = startInclusive; i < endExclusive; i++)
{
    sleep(timeout);
    if(callback(i) === false){
        break;
    }
}

if(onCompleted)
{
    onCompleted();
}
```
### Arguments
**startInclusive:** The initial value of the iterator in the for loop (inclusive). See the above example.

**endExclusive:** The final value of the iterator in the for loop (exclusive). See the above example.

**callback:** The function to call each iteration. The function should accept one parameter for the value of the iterator.

**timeout:** Optional (default=1). The timeout in ms between iterations. This can be an integer, or a function that returns an integer. If timeout is a function, Sequencr.js will provide a parameter for i - the current value being iterated.

**onComplete:** Optional. A function to call when the for loop has completed. There will not be any delay between the final call of `callback` and the call of `onComplete`, so if a delay is required, build it into `onComplete`. `onComplete` is passed a single parameter that will be true if the for loop completed without breaking (by returning false in the `callback` function).

### Examples
**Basic Usage**

```javascript
Sequencr.for(0, 10, function(i)
{
    console.log("Currently at iteration #" + i);
}, 1000, function()
{
    console.log("Done!");
});
```

**Breaking (new)**

To break out of the loop early, return `false` in `callback`. This will immediately result in the `onCompleted` function being called. Any other return value will be ignored.

The above code counts to 10 in the console with one-second timeouts between each iteration. [Try it here](https://jsfiddle.net/ybr30pq4/) (don't forget to open your JavaScript console)!

**Passing Different Parameters**

To pass parameters (for instance, `myfunction(a, b, c)`), use anonymous functions.

```javascript
Sequencr.for(0, 10, function(i)
{
    myfunction(a, b, c); //i won't be offended if you don't use it.
}, 10);
```

**Preserving Scope**

To preserve scope use JavaScript's built-in `apply` function. Otherwise `this` will refer to `Sequencr` itself. 

```javascript
Sequencr.for.apply(this, [0, 10, myfunction, 10, completeCallback]);
```

**Using the `onComplete` Callback**

Just declare the function anywhere and pass the name in. If you need to pass parameters in, use the technique illustrated above.

```javascript
function completeCallback()
{
    console.log("Sequencr.for is done!");
}

Sequencr.for(0, 10, myfunction, 10, completeCallback);
```

If you do use JavaScript's `apply` or `call` to modify the scope, make sure completeCallback is in the correct scope (or else any references to `this` will be messed up). Scope can always be set inside the `onComplete` by using an anonymous function: 

```javascript
function MyThing()
{
    this.x = 100;
    this.completeCallback = function()
    {
        console.log("Sequencr.for is done! By the way, this.x = " + this.x);
    }
}

var that = new MyThing();

Sequencr.for.apply(this, [
    0, 
    3, 
    function(i)
    {
        console.log(i);
    }, 
    1000, 
    function()
    {
        that.completeCallback.call(that);
}]);
```

## Sequencr.do(callback, timeout)
### Description
A simplified version of Sequencr.for that runs infinitely and does not have an onCompleted callback. It's possible to break out of the loop by returning false in the callback. Great for game update loops.

### Arguments

**callback:** The function to call each iteration. The function should accept one parameter for the value of the iterator.

**timeout:** The timeout in ms between iterations. This can be an integer, or a function that returns an integer.

### Examples
**Basic Usage**

```javascript
var i = 0;
Sequencr.do(function()
{
    console.log("Iteration #" + i);
    i++;
    if(i == 10)
    {
        return false;
    }
}, 1000);
```
