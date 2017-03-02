### JavaScript Interview Questions and answers

#### Scopes

1. A globally-scoped variable

```javascript
var a = 1;

// global scope
function one() {
  alert(a); // alerts '1'
}
```
2. Local scope

```javascript
var a = 1;

function two(a) {
  alert(a); // alerts the given argument, not the global value of '1'
}

// local scope again
function three() {
  var a = 3;
  alert(a); // alerts '3'
}
```
3. **Intermediate**: No such thing as block scope in JavaScript (ES5; ES6 introduces let)

```javascript
var a = 1;

function four() {
  if (true) {
    var a = 4;
  }

  alert(a); // alerts '4', not the global value of '1'
}
```

4. **Intermediate**: Object properties

```javascript
var a = 1;

function five() {
  this.a = 5;
}

alert(new five().a); // alerts '5'
```

5. **Advanced**: Closure

```javascript
var a = 1;

var six = (function() {
  var a = 6;

  return function() {
    // JavaScript "closure" means I have access to 'a' in here,
    // because it is defined in the function in which I was defined.
    alert(a); // alerts '6'
  };
})();
```

6. **Advanced**: Prototype-based scope resolution


```javascript
var a = 1;

function seven() {
  this.a = 7;
}

// [object].prototype.property loses to
// [object].property in the lookup chain. For example...

// Won't get reached, because 'a' is set in the constructor above.
seven.prototype.a = -1;

// Will get reached, even though 'b' is NOT set in the constructor.
seven.prototype.b = 8;

alert(new seven().a); // alerts '7'
alert(new seven().b); // alerts '8'
```

7. Global+Local: An extra complex Case

```javascript
var x = 5;

(function () {
    console.log(x);
    var x = 10;
    console.log(x); 
})();
```
This will print out undefined and 10 rather than 5 and 10 since JavaScript always moves variable declarations (not initializations) to the top of the scope, making the code equivalent to:

```javascript
var x = 5;

(function () {
    var x;
    console.log(x);
    x = 10;
    console.log(x); 
})();
```

8. Catch clause-scoped variable

```javascript
var e = 5;
console.log(e);
try {
    throw 6;
} catch (e) {
    console.log(e);
}
console.log(e);
```
This will print out 5, 6, 5. Inside the catch clause e shadows global and local variables. But this special scope is only for the caught variable. If you write var f; inside the catch clause, then it's exactly the same as if you had defined it before or after the try-catch block.

[**Closure In Depth**](http://www.jibbering.com/faq/notes/closures/)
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

#### Prototypal Inheritance
##### Getting started


```javascript
function Person(first, last, age, gender, interests) {
  this.name = {
    first,
    last
  };
  this.age = age;
  this.gender = gender;
  this.interests = interests;
};
```

The methods are all defined on the constructor's prototype, for example:

```javascript
Person.prototype.greeting = function() {
  alert('Hi! I\'m ' + this.name.first + '.');
};
```


Say we wanted to create a Teacher class, like the one we described in our initial object-oriented definition, which inherits all the members from Person, but also includes:

1. A new property, subject — this will contain the subject the teacher teaches.
2. An updated greeting() method, which sounds a bit more formal than the standard greeting() method — more suitable for a teacher addressing some students at school.

##### Defining a Teacher() constructor function
The first thing we need to do is create a Teacher() constructor — add the following below the existing code:


```javascript
function Teacher(first, last, age, gender, interests, subject) {
  Person.call(this, first, last, age, gender, interests);

  this.subject = subject;
}
```

> This looks similar to the Person constructor in many ways, but there is something strange here that we've not seen before — the call() function. This function basically allows you to call a function defined somewhere else, but in the current context. The first parameter specifies the value of this that you want to use when running the function, and the other parameters specify the parameters that the function should have passed to it when it runs.

> So in this case we are effectively running the Person() constructor function (see above) inside the Teacher() constructor function, resulting in the same properties being defined inside Teacher(), but using the values of the parameters passed to Teacher(), not Person() (we are using simply this as the value of this passed to call(), meaning that this will be the Teacher() function).

> The last line inside the constructor simply defines the new subject property that teachers are going to have, which generic people don't have.

> As a note, we could have simply done this:

```javascript
function Teacher(first, last, age, gender, interests, subject) {
  this.name = {
    first,
    last
  };
  this.age = age;
  this.gender = gender;
  this.interests = interests;
  this.subject = subject;
}
```
> But this is just redefining the properties anew, not inheriting them from Person(), so it defeats the point of what we are trying to do. It also takes more lines of code.

##### Setting Teacher()'s prototype and constructor reference

> All is good so far, but we have a problem. We have defined a new constructor, and it has a prototype property that by default just contains a reference to the constructor function itself (try entering Teacher.prototype.constructor into your JavaScript console at this point). We need to get Teacher() to inherit the methods defined on Person()'s prototype. So how do we do that?

1. Add the following line below your previous addition: 
```javascript 
Teacher.prototype = Object.create(Person.prototype); 
``` 
Here our friend create() comes to the rescue again — in this case we are using it to create a new object based on the value of the object refered by Person.prototype. (The Person() constructor's prototype object.) We then set this new object to be the value of Teacher.prototype. This means that Teacher.prototype will now inherit all the methods available on Person.prototype.

2. We need to do one more thing before we move on — after adding the last line, the Teacher() prototype's constructor property is now equal to Person(), because we just set Teacher.prototype to be equal to an object that is a copy of Person.prototype! Try saving your code, loading the page in a browser, and entering Teacher.prototype.constructor into the console again to verify.

3. This can become a problem, so we need to set this right — you can do so by going back to your source code and adding the following line at the bottom:
```javascript
Teacher.prototype.constructor = Teacher;
```

##### Giving Teacher() a new greeting() function
To finish off our code, we need to define a new greeting() function on the Teacher() constructor.

The easiest way to do this is to define it on Teacher()'s prototype — add the following at the bottom of your code:

```javascript
Teacher.prototype.greeting = function() {
  var prefix;

  if (this.gender === 'male' || this.gender === 'Male' || this.gender === 'm' || this.gender === 'M') {
    prefix = 'Mr.';
  } else if (this.gender === 'female' || this.gender === 'Female' || this.gender === 'f' || this.gender === 'F') {
    prefix = 'Mrs.';
  } else {
    prefix = 'Mx.';
  }

  alert('Hello. My name is ' + prefix + ' ' + this.name.last + ', and I teach ' + this.subject + '.');
};
```
This alerts the teacher's greeting, which also uses an appropriate name prefix for their gender, worked out using a conditional statement.

##### Trying the example out

Now you've entered all the code, try creating an object instance from Teacher() by putting the following at the bottom of your JavaScript (or something similar of your choosing):

```javascript
var teacher1 = new Teacher('Dave', 'Griffiths', 31, 'male', ['football', 'cookery'], 'mathematics');
```
Now save and refresh, and try accessing the properties and methods of your new teacher1 object, for example:
```javascript
teacher1.name.first;
teacher1.interests[0];
teacher1.bio();
teacher1.subject;
teacher1.greeting();
```
These should all work just fine; the first three access members that were inherited from the generic Person() constructor (class), while the last two access members that are only available on the more specialized Teacher() constructor (class).

--------------------------------------------------------------------------------------------------------------------------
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


---
layout: post
permalink: /everything-you-wanted-to-know-about-javascript-scope/
title: Everything you wanted to know about JavaScript scope
path: 2013-12-29-everything-you-wanted-to-know-about-javascript-scope.md
tags:
- Scope
- Globals
- this
- JavaScript
---

The JavaScript language has a few concepts of "scope", none of which are straightforward or easy to understand as a new JavaScript developer (and even some experienced JavaScript developers). This post is aimed at those wanting to learn about the many depths of JavaScript after hearing words such as `scope`, `closure`, `this`, `namespace`, `function scope`, `global scope`, `lexical scope` and `public/private scope`. Hopefully by reading this post you'll know the answers to:

- What is Scope?
- What is Global/Local Scope?
- What is a Namespace and how does it differ to Scope?
- What is the `this` keyword and how does Scope affect it?
- What is Function/Lexical Scope?
- What are Closures?
- What is Public/Private Scope?
- How can I understand/create/do all of the above?

### What is Scope?
In JavaScript, scope refers to the current context of your code. Scopes can be _globally_ or _locally_ defined. Understanding JavaScript scope is key to writing bulletproof code and being a better developer. You'll understand where variables/functions are accessible, be able to change the scope of your code's context and be able to write faster and more maintainable code, as well as debug much faster.

Thinking about scope is easy, are we inside `Scope A` or `Scope B`?

### What is Global Scope?
Before you write a line of JavaScript, you're in what we call the `Global Scope`. If we declare a variable, it's defined globally:

{% highlight javascript %}
// global scope
var name = 'Todd';
{% endhighlight %}

Global scope is your best friend and your worst nightmare, learning to control your scopes is easy and in doing so, you''ll run into no issues with global scope problems (usually namespace clashes). You'll often hear people saying "Global Scope is _bad_", but never really justifying as to _why_. Global scope isn't bad, you need it to create Modules/APIs that are accessible across scopes, you must use it to your advantage and not cause issues.

Everyone's used jQuery before, as soon as you do this...

{% highlight javascript %}
jQuery('.myClass');
{% endhighlight %}

... we're accessing jQuery in _global_ scope, we can refer to this access as the `namespace`. The namespace is sometimes an interchangeable word for scope, but usually the refers to the highest level scope. In this case, `jQuery` is in the global scope, and is also our namespace. The `jQuery` namespace is defined in the global scope, which acts as a namespace for the jQuery library as everything inside it becomes a descendent of that namespace.

### What is Local Scope?
A local scope refers to any scope defined past the global scope. There is typically one global scope, and each function defined has its own (nested) local scope. Any function defined within another function has a local scope which is linked to the outer function.

If I define a function and create variables inside it, those variables becomes locally scoped. Take this example:

{% highlight javascript %}
// Scope A: Global scope out here
var myFunction = function () {
  // Scope B: Local scope in here
};
{% endhighlight %}

Any locally scoped items are not visible in the global scope - _unless_ exposed, meaning if I define functions or variables within a new scope, it's inaccessible _outside_ of that current scope. A simple example of this is the following:

{% highlight javascript %}
var myFunction = function () {
  var name = 'Todd';
  console.log(name); // Todd
};
// Uncaught ReferenceError: name is not defined
console.log(name);
{% endhighlight %}

The variable `name` is scoped locally, it isn't exposed to the parent scope and therefore undefined.

### Function scope
All scopes in JavaScript are created with `Function Scope` _only_, they aren't created by `for` or `while` loops or expression statements like `if` or `switch`. New functions = new scope - that's the rule. A simple example to demonstrate this scope creation:

{% highlight javascript %}
// Scope A
var myFunction = function () {
  // Scope B
  var myOtherFunction = function () {
    // Scope C
  };
};
{% endhighlight %}

It's easy to create new scope and create local variables/functions/objects.

### Lexical Scope
Whenever you see a function within another function, the inner function has access to the scope in the outer function, this is called Lexical Scope or Closure - also referred to as Static Scope. The easiest way to demonstrate that again:

{% highlight javascript %}
// Scope A
var myFunction = function () {
  // Scope B
  var name = 'Todd'; // defined in Scope B
  var myOtherFunction = function () {
    // Scope C: `name` is accessible here!
  };
};
{% endhighlight %}

You'll notice that `myOtherFunction` _isn't_ being called here, it's simply defined. Its order of call also has effect on how the scoped variables react, here I've defined my function and called it _under_ another `console` statement:

{% highlight javascript %}
var myFunction = function () {
  var name = 'Todd';
  var myOtherFunction = function () {
    console.log('My name is ' + name);
  };
  console.log(name);
  myOtherFunction(); // call function
};

// Will then log out:
// `Todd`
// `My name is Todd`
{% endhighlight %}

Lexical scope is easy to work with, _any_ variables/objects/functions defined in _its_ parent scope, are available in the scope chain. For example:

{% highlight javascript %}
var name = 'Todd';
var scope1 = function () {
  // name is available here
  var scope2 = function () {
    // name is available here too
    var scope3 = function () {
      // name is also available here!
    };
  };
};
{% endhighlight %}

The only important thing to remember is that Lexical scope does _not_ work backwards. Here we can see how Lexical scope _doesn't_ work:

{% highlight javascript %}
// name = undefined
var scope1 = function () {
  // name = undefined
  var scope2 = function () {
    // name = undefined
    var scope3 = function () {
      var name = 'Todd'; // locally scoped
    };
  };
};
{% endhighlight %}

I can always return a reference to `name`, but never the variable itself.

### Scope Chain
Scope chains establish the scope for a given function. Each function defined has its own nested scope as we know, and any function defined within another function has a local scope which is linked to the outer function - this link is called the chain. It's always the _position_ in the code that defines the scope. When resolving a variable, JavaScript starts at the innermost scope and searches outwards until it finds the variable/object/function it was looking for.

### Closures
Closures ties in very closely with Lexical Scope. A better example of how the _closure_ side of things works, can be seen when returning a _function reference_ - a more practical usage. Inside our scope, we can return things so that they're available in the parent scope:

{% highlight javascript %}
var sayHello = function (name) {
  var text = 'Hello, ' + name;
  return function () {
    console.log(text);
  };
};
{% endhighlight %}

The `closure` concept we've used here makes our scope inside `sayHello` inaccessible to the public scope. Calling the function alone will do nothing as it _returns_ a function:

{% highlight javascript %}
sayHello('Todd'); // nothing happens, no errors, just silence...
{% endhighlight %}

The function returns a function, which means it needs assignment, and _then_ calling:

{% highlight javascript %}
var helloTodd = sayHello('Todd');
helloTodd(); // will call the closure and log 'Hello, Todd'
{% endhighlight %}

Okay, I lied, you _can_ call it, and you may have seen functions like this, but this will call your closure:

{% highlight javascript %}
sayHello('Bob')(); // calls the returned function without assignment
{% endhighlight %}

AngularJS uses the above technique for its `$compile` method, where you pass the current scope reference into the closure:

{% highlight javascript %}
$compile(template)(scope);
{% endhighlight %}

Meaning we could guess that their code would (over-simplified) look like this:

{% highlight javascript %}
var $compile = function (template) {
  // some magic stuff here
  // scope is out of scope, though...
  return function (scope) {
    // access to `template` and `scope` to do magic with too
  };
};
{% endhighlight %}

A function doesn't _have_ to return in order to be called a closure though. Simply accessing variables outside of the immediate lexical scope creates a closure.

### Scope and 'this'
Each scope binds a different value of `this` depending on how the function is invoked. We've all used the `this` keyword, but not all of us understand it and how it differs when invoked. By default `this` refers to the outer most global object, the `window`. We can easily show how invoking functions in different ways binds the `this` value differently:

{% highlight javascript %}
var myFunction = function () {
  console.log(this); // this = global, [object Window]
};
myFunction();

var myObject = {};
myObject.myMethod = function () {
  console.log(this); // this = Object { myObject }
};

var nav = document.querySelector('.nav'); // <nav class="nav">
var toggleNav = function () {
  console.log(this); // this = <nav> element
};
nav.addEventListener('click', toggleNav, false);
{% endhighlight %}

There are also problems that we run into when dealing with the `this` value, for instance if I do this, even inside the same function the scope can be changed and the `this` value can be changed:

{% highlight javascript %}
var nav = document.querySelector('.nav'); // <nav class="nav">
var toggleNav = function () {
  console.log(this); // <nav> element
  setTimeout(function () {
    console.log(this); // [object Window]
  }, 1000);
};
nav.addEventListener('click', toggleNav, false);
{% endhighlight %}

So what's happened here? We've created new scope which is not invoked from our event handler, so it defaults to the `window` Object as expected. There are several things we can do if we want to access the proper `this` value which isn't affected by the new scope. You might have seen this before, where we can cache a reference to the `this` value using a `that` variable and refer to the lexical binding:

{% highlight javascript %}
var nav = document.querySelector('.nav'); // <nav class="nav">
var toggleNav = function () {
  var that = this;
  console.log(that); // <nav> element
  setTimeout(function () {
    console.log(that); // <nav> element
  }, 1000);
};
nav.addEventListener('click', toggleNav, false);
{% endhighlight %}

This is a neat little trick to be able to use the proper `this` value and resolve problems with newly created scope.

### Changing scope with .call(), .apply() and .bind()
Sometimes you need to manipulate the scopes of your JavaScript depending on what you're looking to do. A simple demonstration of how to change the scope when looping:

{% highlight javascript %}
var links = document.querySelectorAll('nav li');
for (var i = 0; i < links.length; i++) {
  console.log(this); // [object Window]
}
{% endhighlight %}

The `this` value here doesn't refer to our elements, we're not invoking anything or changing the scope. Let's look at how we can change scope (well, it looks like we change scope, but what we're really doing is changing the _context_ of how the function is called).

#### .call() and .apply()

The `.call()` and `.apply()` methods are really sweet, they allows you to pass in a scope to a function, which binds the correct `this` value. Let's manipulate the above function to make it so that our `this` value is each element in the array:

{% highlight javascript %}
var links = document.querySelectorAll('nav li');
for (var i = 0; i < links.length; i++) {
  (function () {
    console.log(this);
  }).call(links[i]);
}
{% endhighlight %}

You can see I'm passing in the current element in the Array iteration, `links[i]`, which changes the scope of the function so that the `this` value becomes that iterated element. We can then use the `this` binding if we wanted. We can use either `.call()` or `.apply()` to change the scope, but any further arguments are where the two differ: `.call(scope, arg1, arg2, arg3)` takes individual arguments, comma separated, whereas `.apply(scope, [arg1, arg2])` takes an Array of arguments.

It's important to remember that using `.call()` or `.apply()` actually invokes your function, so instead of doing this:

{% highlight javascript %}
myFunction(); // invoke myFunction
{% endhighlight %}

You'll let `.call()` handle it and chain the method:

{% highlight javascript %}
myFunction.call(scope); // invoke myFunction using .call()
{% endhighlight %}

#### .bind()
Unlike the above, using `.bind()` does not _invoke_ a function, it merely binds the values before the function is invoked. It's a real shame this was introduced in ECMAScript 5 and not earlier as this method is fantastic. As you know we can't pass parameters into function references, something like this:

{% highlight javascript %}
// works
nav.addEventListener('click', toggleNav, false);

// will invoke the function immediately
nav.addEventListener('click', toggleNav(arg1, arg2), false);
{% endhighlight %}

We _can_ fix this, by creating a new function inside it:

{% highlight javascript %}
nav.addEventListener('click', function () {
  toggleNav(arg1, arg2);
}, false);
{% endhighlight %}

But again this changes scope and we're creating a needless function again, which will be costly on performance if we were inside a loop and binding event listeners. This is where `.bind()` shines through, as we can pass in arguments but the functions are not called:

{% highlight javascript %}
nav.addEventListener('click', toggleNav.bind(scope, arg1, arg2), false);
{% endhighlight %}

The function isn't invoked, and the scope can be changed if needed, but arguments are sat waiting to be passed in.

### Private and Public Scope
In many programming languages, you'll hear about `public` and `private` scope, in JavaScript there is no such thing. We can, however, emulate public and private scope through things like Closures.

By using JavaScript design patterns, such as the `Module` pattern for example, we can create `public` and `private` scope. A simple way to create private scope, is by wrapping our functions inside a function. As we've learned, functions create scope, which keeps things out of the global scope:

{% highlight javascript %}
(function () {
  // private scope inside here
})();
{% endhighlight %}

We might then add a few functions for use in our app:

{% highlight javascript %}
(function () {
  var myFunction = function () {
    // do some stuff here
  };
})();
{% endhighlight %}

But when we come to calling our function, it would be out of scope:

{% highlight javascript %}
(function () {
  var myFunction = function () {
    // do some stuff here
  };
})();

myFunction(); // Uncaught ReferenceError: myFunction is not defined
{% endhighlight %}

Success! We've created private scope. But what if I want the function to be public? There's a great pattern (called the Module Pattern [and Revealing Module Pattern]) which allows us to scope our functions correctly, using private and public scope and an `Object`. Here I grab my global namespace, called `Module`, which contains all of my relevant code for that module:

{% highlight javascript %}
// define module
var Module = (function () {
  return {
    myMethod: function () {
      console.log('myMethod has been called.');
    }
  };
})();

// call module + methods
Module.myMethod();
{% endhighlight %}

The `return` statement here is what returns our `public` methods, which are accessible in the global scope - _but_ are `namespaced`. This means our Module takes care of our namespace, and can contain as many methods as we want. We can extend the Module as we wish:

{% highlight javascript %}
// define module
var Module = (function () {
  return {
    myMethod: function () {

    },
    someOtherMethod: function () {

    }
  };
})();

// call module + methods
Module.myMethod();
Module.someOtherMethod();
{% endhighlight %}

So what about private methods? This is where a lot of developers go wrong and pollute the global namespace by dumping all their functions in the global scope. Functions that help our code _work_ do not need to be in the global scope, only the API calls do - things that _need_ to be accessed globally in order to work. Here's how we can create private scope, by _not_ returning functions:

{% highlight javascript %}
var Module = (function () {
  var privateMethod = function () {

  };
  return {
    publicMethod: function () {

    }
  };
})();
{% endhighlight %}

This means that `publicMethod` can be called, but `privateMethod` cannot, as it's privately scoped! These privately scoped functions are things like helpers, addClass, removeClass, Ajax/XHR calls, Arrays, Objects, anything you can think of.

Here's an interesting twist though, anything in the same scope has access to anything in the same scope, even _after_ the function has been returned. Which means, our `public` methods have _access_ to our `private` ones, so they can still interact but are unaccessible in the global scope.

{% highlight javascript %}
var Module = (function () {
  var privateMethod = function () {

  };
  return {
    publicMethod: function () {
      // has access to `privateMethod`, we can call it:
      // privateMethod();
    }
  };
})();
{% endhighlight %}

This allows a very powerful level of interactivity, as well as code security. A very important part of JavaScript is ensuring security, which is exactly _why_ we can't afford to put all functions in the global scope as they'll be publicly available, which makes them open to vulnerable attacks.

Here's an example of returning an Object, making use of `public` and `private` methods:

{% highlight javascript %}
var Module = (function () {
  var myModule = {};
  var privateMethod = function () {

  };
  myModule.publicMethod = function () {

  };
  myModule.anotherPublicMethod = function () {

  };
  return myModule; // returns the Object with public methods
})();

// usage
Module.publicMethod();
{% endhighlight %}

One neat naming convention is to begin `private` methods with an underscore, which visually helps you differentiate between public and private:

{% highlight javascript %}
var Module = (function () {
  var _privateMethod = function () {

  };
  var publicMethod = function () {

  };
})();
{% endhighlight %}

This helps us when returning an anonymous `Object`, which the Module can use in Object fashion as we can simply assign the function references:

{% highlight javascript %}
var Module = (function () {
  var _privateMethod = function () {

  };
  var publicMethod = function () {

  };
  return {
    publicMethod: publicMethod,
    anotherPublicMethod: anotherPublicMethod
  }
})();
{% endhighlight %}

Happy scoping!
















 NERD_tree_1  Networking.md  jquery-questions.md                                                                                                                         X
" Press ? for help

.. (up a dir)
/home/himanshu/interview_wiki/JavaScript.wiki/
  Angularjs.md
  DataStructure.md
  Home.md
  HTML-Questions.md
  JavaScript-Questions--and-Answers.md                                                                                                                                    
  jquery-questions.md
  Networking.md
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                                                                                                                                         
~                                                           
