### JavaScript Interview Questions and answers

#### Object Basics

```javascript
var person = {
  name: ['Bob', 'Smith'],
  age: 32,
  gender: 'male',
  interests: ['music', 'skiing'],
  bio: function() {
    alert(this.name[0] + ' ' + this.name[1] + ' is ' + this.age + ' years old. He likes ' + this.interests[0] + ' and ' + this.interests[1] + '.');
  },
  greeting: function() {
    alert('Hi! I\'m ' + this.name[0] + '.');
  }
};
```
After saving and refreshing, try entering some of the following into your text input:

```javascript
person.name[0] 
// Bob
person.age 
// 32
person.interests[1] 
// music
person.bio() 
// Bob Smith is 32 year old. Hel likes music and skiiing.
person.greeting() 
// Hi I'm Bob.
```
#### Typeof Results


|Type |	Result |
|:----|:-------|
| Undefined |	"undefined" |
| Null |	"object" (see below) |
| Boolean	| "boolean" |
| Number |	"number" |
| String |	"string" |
| Symbol | (new in ECMAScript 2015)	"symbol" |
| Host object (provided by the JS environment) |	Implementation-dependent |
| Function object (implements [[Call]] in ECMA-262 terms) |	"function" |
| Any other object |	"object" |

#### Data Types
1. String
2. Numbers
3. Boolean
4. NULL
5. undefined

#### Closure
* A Closure is an inner function which have access to outer function variables.

```javascript
var hello = function(){
  var text = "hello, " + name;
  return function() {
    console.log(text);
  }
}
```


#### Constructors and object instances

```javascript
  function createNewPerson(name) {
    var obj = {};
    obj.name = name;
    obj.greeting = function() {
      alert('Hi! I\'m ' + this.name + '.');
    };
    return obj;
  }
```
* You can now create a new person by calling this function — try the following lines in your browser's JavaScript console:

```javascript
  var salva = createNewPerson('Salva');
  salva.name;
  salva.greeting()
```
* Replace your previous function with the following

```javascript
  function Person(name) {
    this.name = name;
    this.greeting = function() {
      alert('Hi! I\'m ' + this.name + '.');
    };
  }
```

* So how do we call a constructor to create some objects?

  * Add the following lines below your previous code addition:

```javascript
  var person1 = new Person('Bob');
  var person2 = new Person('Sarah');
```
#### Object.seal()
> By default, objects are extensible (new properties can be added to them). Sealing an object prevents new properties from being added and marks all existing properties as non-configurable. This has the effect of making the set of properties on the object fixed and immutable. Making all properties non-configurable also prevents them from being converted from data properties to accessor properties and vice versa, but it does not prevent the values of data properties from being changed. Attempting to delete or add properties to a sealed object, or to convert a data property to accessor or vice versa, will fail, either silently or by throwing a TypeError (most commonly, although not exclusively, when in strict mode code).

### Example:-

```javascript
var obj = {
  prop: function() {},
  foo: 'bar'
};

// New properties may be added, existing properties may be changed or removed.
obj.foo = 'baz';
obj.lumpy = 'woof';
delete obj.prop;

var o = Object.seal(obj);

o === obj; // true
Object.isSealed(obj); // === true

// Changing property values on a sealed object still works.
obj.foo = 'quux';

// But you can't convert data properties to accessors, or vice versa.
Object.defineProperty(obj, 'foo', { get: function() { return 'g'; } });
// throws a TypeError

// Now any changes, other than to property values, will fail.
obj.quaxxor = 'the friendly duck'; // silently doesn't add the property
delete obj.foo; // silently doesn't delete the property

// ...and in strict mode such attempts will throw TypeErrors.
function fail() {
  'use strict';
  delete obj.foo;
  // throws a TypeError
  obj.sparky = 'arf'; // throws a TypeError
}
fail();

// Attempted additions through Object.defineProperty will also throw.
Object.defineProperty(obj, 'ohai', { value: 17 });
// throws a TypeError
Object.defineProperty(obj, 'foo', { value: 'eit' });
// changes existing property value
```

#### Object.freeze()
>
Nothing can be added to or removed from the properties set of a frozen object. Any attempt to do so will fail, either silently or by throwing a TypeError exception (most commonly, but not exclusively, when in strict mode).

Values cannot be changed for data properties. Accessor properties (getters and setters) work the same (and still give the illusion that you are changing the value). Note that values that are objects can still be modified, unless they are also frozen.

### Example
```javascript
var obj = {
  prop: function() {},
  foo: 'bar'
};

// New properties may be added, existing properties may be changed or removed
obj.foo = 'baz';
obj.lumpy = 'woof';
delete obj.prop;

// Both the object being passed as well as the returned object will be frozen.
// It is unnecessary to save the returned object in order to freeze the original.
var o = Object.freeze(obj);

o === obj; // true
Object.isFrozen(obj); // === true

// Now any changes will fail
obj.foo = 'quux'; // silently does nothing
obj.quaxxor = 'the friendly duck'; // silently doesn't add the property

// ...and in strict mode such attempts will throw TypeErrors
function fail(){
  'use strict';
  obj.foo = 'sparky'; // throws a TypeError
  delete obj.quaxxor; // throws a TypeError
  obj.sparky = 'arf'; // throws a TypeError
}

fail();

// Attempted changes through Object.defineProperty will also throw
Object.defineProperty(obj, 'ohai', { value: 17 });
 // throws a TypeError
Object.defineProperty(obj, 'foo', { value: 'eit' });
 // throws a TypeError
```

---

The following example shows that object values in a frozen object can be mutated (freeze is shallow).

```javascript
obj1 = {
  internal: {}
};

Object.freeze(obj1);
obj1.internal.a = 'aValue';

obj1.internal.a // 'aValue'

// To make obj fully immutable, freeze each object in obj.
// To do so, we use this function.
function deepFreeze(obj) {

  // Retrieve the property names defined on obj
  var propNames = Object.getOwnPropertyNames(obj);

  // Freeze properties before freezing self
  propNames.forEach(function(name) {
    var prop = obj[name];

    // Freeze prop if it is an object
    if (typeof prop == 'object' && prop !== null)
      deepFreeze(prop);
  });

  // Freeze self (no-op if already frozen)
  return Object.freeze(obj);
}

obj2 = {
  internal: {}
};

deepFreeze(obj2);
obj2.internal.a = 'anotherValue';
obj2.internal.a; // undefined
```

## Manipulating the browser history
The DOM window object provides access to the browser's history through the history object. It exposes useful methods and properties that let you move back and forth through the user's history, as well as -- starting with HTML5 -- manipulate the contents of the history stack.

### Traveling through historyEDIT

#### Moving forward and backward

To move backword in history

```javascript
window.history.back();
```

Similarly, you can move forward (as if the user clicked the Forward button), like this:

```javascript
window.history.forward();
```

#### Moving to a specific point in history
You can use the go() method to load a specific page from session history, identified by its relative position to the current page (with the current page being, of course, relative index 0).

To move back one page (the equivalent of calling back()):

```javascript
window.history.go(-1);
```


To move forward a page, just like calling forward():

```javascript
window.history.go(1);
```

You can determine the number of pages in the history stack by looking at the value of the length property:

```javascript
var numberOfEntries = window.history.length;
```

## Window

> The window object represents a window containing a DOM document; the document property points to the DOM document loaded in that window. A window for a given document can be obtained using the document.defaultView property.

This section provides a brief reference for all of the methods, properties, and events available through the DOM window object. The window object implements the Window interface, which in turn inherits from the AbstractView interface. Some additional global functions, namespaces, objects, interfaces, and constructors, not typically associated with the window, but available on it, are listed in the JavaScript Reference and DOM Reference.

In a tabbed browser, such as Firefox, each tab contains its own window object (and if you're writing an extension, the browser window itself is a separate window too - see Working with windows in chrome code for more information). That is, the window object is not shared between tabs in the same window. Some methods, namely window.resizeTo and window.resizeBy apply to the whole window and not to the specific tab the window object belongs to. Generally, anything that can't reasonably pertain to a tab pertains to the window instead.

### Properties

#### Window.applicationCache



#### XMLHTTPRequest
### Properties

##### XMLHttpRequest.onreadystatechange
  * An EventHandler that is called whenever the readyState attribute changes.

##### XMLHttpRequest.readyState
  * Returns an unsigned short, the state of the request.

##### XMLHttpRequest.response
  * Returns an ArrayBuffer, Blob, Document, JavaScript object, or a DOMString, depending on the value of XMLHttpRequest.responseType. that contains the response entity body.

##### XMLHttpRequest.responseText
  * Returns a DOMString that contains the response to the request as text, or null if the request was unsuccessful or has not yet been sent.

##### XMLHttpRequest.responseType
  * Is an enumerated value that defines the response type.

##### XMLHttpRequest.responseURL
  * Returns the serialized URL of the response or the empty string if the URL is null.

##### XMLHttpRequest.responseXML   Not available to workers
  * Returns a Document containing the response to the request, or null if the request was unsuccessful, has not yet been sent, or cannot be parsed as XML or HTML.

##### XMLHttpRequest.status
  * Returns an unsigned short with the status of the response of the request.

##### XMLHttpRequest.statusText
  * Returns a DOMString containing the response string returned by the HTTP server. Unlike XMLHTTPRequest.status, this includes the entire text of the response message ("200 OK", for example).

### Calculating Page Load Time In JavaScript
```html
<doctype html>
<html>
    <head>
        <script type="text/javascript">
            var timerStart = Date.now();
        </script>
        <!-- do all the stuff you need to do -->
    </head>
    <body>
        <!-- put everything you need in here -->

        <script type="text/javascript">
             $(document).ready(function() {
                 console.log("Time until DOMready: ", Date.now()-timerStart);
             });
             $(window).load(function() {
                 console.log("Time until everything loaded: ", Date.now()-timerStart);
             });
        </script>
    </body>
</html>
```

#### Inheritance with the prototype chainEDIT
##### Inheriting properties
> JavaScript objects are dynamic "bags" of properties (referred to as own properties). JavaScript objects have a link to a prototype object. When trying to access a property of an object, the property will not only be sought on the object but on the prototype of the object, the prototype of the prototype, and so on until either a property with a matching name is found or the end of the prototype chain is reached.


Here is what happens when trying to access a property:
```javascript
// Let's assume we have object o, with its own properties a and b:
// {a: 1, b: 2}
// o.[[Prototype]] has properties b and c:
// {b: 3, c: 4}
// Finally, o.[[Prototype]].[[Prototype]] is null.
// This is the end of the prototype chain as null,
// by definition, null has no [[Prototype]].
// Thus, the full prototype chain looks like:
// {a:1, b:2} ---> {b:3, c:4} ---> null

console.log(o.a); // 1
// Is there an 'a' own property on o? Yes, and its value is 1.

console.log(o.b); // 2
// Is there a 'b' own property on o? Yes, and its value is 2.
// The prototype also has a 'b' property, but it's not visited.
// This is called "property shadowing"

console.log(o.c); // 4
// Is there a 'c' own property on o? No, check its prototype.
// Is there a 'c' own property on o.[[Prototype]]? Yes, its value is 4.

console.log(o.d); // undefined
// Is there a 'd' own property on o? No, check its prototype.
// Is there a 'd' own property on o.[[Prototype]]? No, check its prototype.
// o.[[Prototype]].[[Prototype]] is null, stop searching,
// no property found, return undefined
```

#### Inheriting "methods"

> JavaScript does not have "methods" in the form that class-based languages define them. In JavaScript, any function can be added to an object in the form of a property. An inherited function acts just as any other property, including property shadowing as shown above (in this case, a form of method overriding).

When an inherited function is executed, the value of this points to the inheriting object, not to the prototype object where the function is an own property.
```javascript
var o = {
  a: 2,
  m: function(b){
    return this.a + 1;
  }
};


console.log(o.m()); // 3
// When calling o.m in this case, 'this' refers to o

var p = Object.create(o);
// p is an object that inherits from o

p.a = 4; // creates an own property 'a' on p
console.log(p.m()); // 5
// when p.m is called, 'this' refers to p.
// So when p inherits the function m of o,
// 'this.a' means p.a, the own property 'a' of p

```

### Different ways to create objects and the resulting prototype chain
