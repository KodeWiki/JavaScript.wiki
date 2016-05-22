## Promises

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


