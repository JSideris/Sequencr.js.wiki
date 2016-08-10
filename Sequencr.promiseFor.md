## Sequencr.promiseFor(startInclusive, endExclusive, callback)
### Description
Calls a function (callback) as if it was the body of a for loop, using promises to chain together each iteration. This is one of the most powerful benefits to using Sequencr.js, and greatly enhances the functionality of native JavaScript promises.

### Arguments
**startInclusive:** The initial value of the iterator in the for loop (inclusive).

**endExclusive:** The final value of the iterator in the for loop (exclusive). Make sure this is finite because the promise chain needs to be set up all at once, so having an extremely large endExclusive can result in non-halting code.

**callback:** The function to call each iteration. The functions may accept one parameter for the value of the iterator. Also, the function may either return a promise (and either resolve or reject it at some point), or nothing. If `callback` returns nothing, the next iteration will run immediately, otherwise `promiseFor` will wait for the current promise to resolve or be rejected.

### Examples
**Basic Usage**

```javascript
function f(i){ //Note i is the iterator value (not used here).
    return new Promise(function(resolve, reject){
        setTimeout(function(){
            console.log(y);
            x++;
            resolve(x);
        }, 1000)
    });
}

//This will execute immediately, counting from 0 - 9 at 1s intervals.
var myPromise = Sequencr.promiseFor(0, 10, f);

//Whenever/later (optional; use if you need a done callback):
myPromise.then(function(){
    console.log("Done!");
});
```

**Breaking**

Breaking out of a promise chain can be accomplished by calling reject function, created by JavaScript:

```javascript
function f(i){
    return new Promise(function(resolve, reject){
        if(i != 5)
            resolve();
        else
            //This will prevent additional iterations from occurring and return an angry smiley error.
            reject(new Error("Too high >:("));
    });
}
```

### Infinite loops
In this version of the library there are no infinite loops (or a `promiseDo` function), because I'm not sure how you would go about setting up the promise-then chain for an indeterminate number of function calls. It's something I'll think about for a future version, and I'm open to suggestions.