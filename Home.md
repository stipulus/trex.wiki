Trex is a library built for both browser based javascript and server-side nodejs. This library contains 10 different work-in-progress light-weight modules that can be used to develop efficient data driven websites in a matter of hours.

***

1. trex.isNode: Boolean value to use in multi-platform javascript files.  
```javascript
var fun = function () {};
if(isNode) {
    process.nextTick(fun);  
} else {
    setTimeout(fun);
}
```