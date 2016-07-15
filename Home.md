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

2. trex.class(): Similare to prototypejs this is for defining a basic class in javascript/nodejs and provides a base for other modules in the trex library.
```javascript
var Item = trex.class({
    construct: function (name) {
        console.log('hello '+name+'!');
    }
});
var item = new Item('tom');
//prints "hello tom!"
```