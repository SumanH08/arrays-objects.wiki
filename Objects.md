Objects

## What are objects?
Objects are key value pairs that is represented as..
```
{
 keyA: 1,
 "keyB": 2,
 "key_c": "Hello",
 ...
}
```

## How do I create an object?
```
var a = {}; // this gives an empty object to start with
```
Then key value pairs can be added into them using..
```
a.hello = "World";
a["hello a"] = "world a"; // note the special character space, you are forced to use the quote notation
a["helloB"] = "world b"; // even without special characters you can use the quotes (but looks ugly)

var hello = "yay";
a[hello] = 10; // to create a key value pair from a variable you are forced to use quote notation
// this is obviously different from a.hello 

a[world] = 20; // this will not work as world is undefined
```

## How do I access values in an object?
Same as creating an object, but everything happens on the right side. i.e. writing happens of LHS of "=", reading happens of RHS of "="
```
var b = a.hello;
var c = a["hello"];
var d = a["hello a"]; // note the space, special chars need quotes notation

var m = "hello a";
var n = a[m]; // accessing through variables need quotes notation
```

## what are nested objects?
Simply an object that has one or more keys whose value is an object
```
{
  a: 10
} // simple object

{
 a: {
  b: 10
 } // nested object
} 
```

## how do I access nested object?
Think of it as accessing a simple object. Compute every step to see what the output is and access objects as a simple object
```
var obj = { a: { b: 10 } }

// obj is an object
var b = obj.a // will give me an object. Note you can use all the available reading notations like quote notation
var c = b.b; // 10
```

## how do i create a nested object?
Same as creating a simple object
```
var a = {}; // creates empty object
var c = { b: 10 }; // an object with key b
a.d = c; // this computes to { d: { b : 10 } } Note you can use quotes notation if needed for special chars
```

## how do I access all keys within an object?
Using Object.keys
```
Object.keys(obj) // gives all keys

Object.keys(obj).forEach(function(key, i) {
  key // is each key
  obj[key] // is value of that key
});
```