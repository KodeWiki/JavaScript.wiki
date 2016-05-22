## Promises
A Promise represents an operation that hasn't completed yet, but is expected in the future. It represents a proxy for a value not necessarily known when the promise is created. The basic syntax of creating a promise goes something like this
```js
new Promise( /* executor */ function(resolve, reject) { ... } );
```
* The executor function is executed immediately by the Promise implementation which provides the resolve and reject functions (the executor is called before the Promise constructor even returns the created object). So, putting a blocking operation inside the executor will defeat the purpose of a promise. We will see this with an example.
* The `resolve` and `reject` functions are bound to the promise and calling them **fulfills** or **rejects** the promise, respectively.
* The executor is expected to initiate some asynchronous work and then, once that completes, call either the `resolve` or `reject` function to resolve the promise's final value or else reject it if an error occurred.

A Promise is in one of these states:

* **Pending - ** initial state, not fulfilled or rejected.
* **Fulfilled - ** meaning that the operation completed successfully.
* **Rejected - ** meaning that the operation failed.

> A pending promise can become either **fulfilled with a value**, or **rejected with a reason (error)**. When either of these happens, the associated handlers queued up by a promise's `then()` method are called.

First we create very simple synchronous and asynchronous delay functions
```js
// Synchronous Delay function
function sync(millis) {
    var startTime = new Date().getTime();   // current time in ms since epoch
    while(new Date().getTime() < startTime + millis);
}

// Asynchronous Delay function
function asyncDelay(millis) {
    setTimeout(function(msg) {
        console.log(new Date(), 'After end of ASYNC delay');
    }, millis);
}
```

Let's test the delay function.
```js
console.log(new Date(), 'Start');
syncDelay(2000);
console.log(new Date(), 'After calling SYNC delay function');
asyncDelay(2000);
console.log(new Date(), 'After calling ASYNC delay function');
```

The output of the above will be. Note the order in which the log statements for sync and async delay functions are printed.  
```bash
Sun May 22 2016 14:57:38 GMT+0530 (IST) 'Start'
Sun May 22 2016 14:57:40 GMT+0530 (IST) 'After end of SYNC delay'
Sun May 22 2016 14:57:40 GMT+0530 (IST) 'After calling SYNC delay function'
Sun May 22 2016 14:57:40 GMT+0530 (IST) 'After calling ASYNC delay function'
Sun May 22 2016 14:57:42 GMT+0530 (IST) 'After end of ASYNC delay'
```

