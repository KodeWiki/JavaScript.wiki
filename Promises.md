## Promises

Let's create a blocking delay function first
```js
function sleep(millis) {
    var startTime = new Date().getTime();   // current time in ms since epoch
    while(new Date().getTime() < startTime + millis);
}
```
