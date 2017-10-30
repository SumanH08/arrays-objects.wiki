## what are arrays
Arrays are series of values with indices starting from zero. Values can be anything like numbers or string or objects
```
var a = [1, 2, {a: 10}, "hello"]
```

## how to create arrays
```
var a = []; //creates an empty array
a[1] = 10; // adds 10 to index 1. Note you can only use square bracket notation, there is no dot notation for arrays

// you can also push values to the end of an array
a.push(10); // this will add 10 to the end of the array

var n = 10;
a[n] // will give 11th element in the array a
```

## how to create arrays of objects
It is a simple combination of creating simple objects and adding them to the array
```
var a = []; // empty object
for(var i = 0; i < 10; ++i) {
  var obj = {}; // empty object
  obj.count = i;
  obj["count 2"] = i * 2;
  a[i] = obj;
  // or you can do a.push(obj)
}

// this will compute to
a = [{count : 0, "count 2" : 0}, ...] 
```
Or if you already have an array of values and want to transform into array of objects...
```
var a = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
var b = a.map(function(item, i){
  var obj = {};
  obj.count = item;
  obj["count 2"] = item * 2;
  return obj;

  // or you can simply say return { count: item, "count 2": item * 2 }; (simply skipping the variable b and then adding keys)
});

```

## how do i create an object of arrays?
This question doesnt mean much. What is more meaningful is how do i create an object with keys that have values as arrays.

```
var a = {}; // create empty object

var b = [1, 2, 3, 4, 5];

b.forEach(function(item, i){
 a["key"+i] = b; // or any array you want to form
});

a = {
 key1: [1, 2, 3, 4, 5],
 key2: [1, 2, 3, 4, 5],
 ...
}

```

## I have an object with some keys. I want to convert it into an array. How?
```
var a = { key1: 1, key2: 2, key3: 3 };

// to convert an object into an array you will always have to go through its keys (using Object.keys(a)) and read its corresponding values (using a[key] // key is passed from forEach or map) 

// transform a to [{key1: 1}, {key2: 2} ...]
var b = Object.keys(a).map(function(key, i) {
 var obj = {};
 obj[key] = a[key]; // this computes to obj["key1"] = 1 in the first iteration
 return obj; // { key1: 1 } in the first iteration (only b will an array)
})

// transform a to [["key1", 1], ["key2", 2] ...];
var c = Object.keys(a).map(function(key, i){ // note you only get keys, not values
 var element = [];
 element[0] = key;
 element[1] = a[key];
 // element will now be ["key1", 1] in the first iteration
 return element;
});
```