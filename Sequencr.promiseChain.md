## Sequencr.promiseChain(callbacks)
### Description
Calls a chain of functions in order similar to `Sequencer.chain`, except using promises. This is useful for functions that contain asynchronous operations.

`Sequencr.promiseChain` is a bit different from JavaScript's Promise.all, which executes all the functions at once, returning an array of values. It's more like a chain of `Promise.then`. For instance,

```javascript
var myPromise = function1()
    .then(function2)
    .then(function3);
```

becomes this:

```javascript
var myPromise = Sequencr.promiseChain([function1, function2, function3]);
```

### Arguments:
**callbacks:** An array of functions to be called one at a time. Functions may accept one parameter for the resolved return value of the previous function. Also, each function must return a promise (and either resolve or reject it at some point).

### Examples
**Basic Usage**

```javascript
var myPromise = Sequencr.promiseChain([
function(){
    return new Promise(function(resolve, reject){
        resolve(100); //Arbitrary value.
    });
}, 
function(x){
    return new Promise(function(resolve, reject){
        resolve(x * 2); //Arbitrary value.
    });
}, 
function(x){
    return new Promise(function(resolve, reject){
        resolve(x + 10); //Arbitrary value.
    });
}, 
]);

//Whenever/later:
myPromise.then(function(x){
    console.log(x); //Will print 210, given the above sequence.
});
```

At the moment, the scope of `this` may change (just as it would with native promise methodologies). I will be looking into fixing this problem in a future update.

There isn't much more to say since this is just an extension of functionality that's already built into JavaScript. If you're not familiar with promises, there are plenty of resources available online (especially check out YouTube, and while you're at it, subscribe to my channel - https://www.youtube.com/c/joshsideris). 

I will say that one benefit of using `Sequencr.promiseChain` over `Sequencr.chain` is that the functions being chained can each make async calls.
