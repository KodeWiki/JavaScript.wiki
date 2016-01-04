### Numbers

```javascript
var intVar = 10
typeof intVar           // 'number'

var a = 10.3456e3       // 10345.6
var inf = -11 / 0       // -Infinity
var nan = 2 / 'string'  // NaN : Non-sensical mathematical operation
```

#### `NaN`
It represents a non-sensical mathematical statement. To check if a variable is `NaN`, `isNaN()` method should be used
```javascript
isNaN(3)                    // false
isNaN('3')                  // false
isNaN('three')              // true
console.log(NaN == NaN)     // one non-sensical math op is not equal to other
```


#### `undefined`
- a variable that does not point to a real value has `undefined` as value
- a function that does not return anything returns `undefined`

#### `null`
`TODO` to be completed later

### Strings

### Booleans
- Boolean Operators `&&`, `||`, `==`, `!`, `!=`, `<=`, `>=`
- `&&` and `||` operators : returns last value required for computation of expression. Also in case of these operators an expression is evaluated if necessary

```javascript
console.log(null || 'b')            // 'b', useful for setting a fallback value
                                    // incase runtime value is emtpy or null
console.log('a' || 'b')             // 'a'
console.log('a' && 'b')             // 'b'
console.log(null && 'b')            // null
```
```javascript
function isTrue(val) {
    boolVal = val ? true : false    // alternative : Boolean(val)
    console.log(val + ' is ' + boolVal)
}

isTrue(NaN)
isTrue(null)
isTrue(undefined)
isTrue('')
isTrue('a')
isTrue(0)
isTrue(1)
```