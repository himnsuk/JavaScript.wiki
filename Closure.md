## Be careful with setTimeout in loops
setTimeout is a great tool in JavaScript, but it has its drawbacks and problems you should be aware of:

There isn't a cross-browser way of passing a timeout callback with arguments. Only modern browsers support the following syntax:
```
setTimeout(myFunction, 1000, myVariable);
```

There are workarounds that look like this:
```
setTimeout(function(){
  myFunction(myVariable);
}, 1000);
```

but this leads to the following problem:

The variables you're passing in don't keep their initial values, so if you're changing them (as in a for loop) please be aware:

```
for (i = 1; i <= 5; ++i) {
  setTimeout(function(){
    console.log(i);
  }, 1000);
}
```

This will output the value 6 five times, which is not the intention.

### Fortunately, there's a workaround for this
Set the timeout from within a function
```
for (i = 1; i <= 5; ++i) {
  setDelay(i);
}

function setDelay(i) {
  setTimeout(function(){
    console.log(i);
  }, 1000);
}
```

And there you have it! It's also a bit more elegant for larger projects.

The variables you're passing in don't keep their initial values, so if you're changing them (as in a for loop) please be aware:
```
for (var i = 1; i <= 5; ++i) {
    (function(n) {
        setTimeout(function(){
            console.log(n);
        }, 1000);
    }(i));
}
```