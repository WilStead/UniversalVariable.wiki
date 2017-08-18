# Home
This guide should give you a basic idea of how to use the `let` class to declare and reference "universal variables."

## Initialization
Although `let` is a .NET class like any other, and instances can be constructed with `let()`, you can also assign almost any value directly with statements like the following:

```c#
let i = 42;
let j = "Hello, World!";
let k = true;
let l = new object[] { 42, "Hello", true };
```

If you *do* want to use the standard class constructors, there are overloads for just about every basic variable type (`int`, `bool`, `string`, etc.). There is also a constructor which accepts anything that implements `IDictionary<string, object>` (including the dynamic `ExpandoObject`), and will create a `let` object with properties matching the values in the dictionary.

There are also constructors which accept `object`, `object[]`, `object[][]`, and `object[,]`. Most classes can be assigned to a `let` as objects, and the constructor will attempt to copy all public fields and properties of the source as properties in the `let` object's collection.

Finally, there is a constructor that accepts another `let` object, which creates a deep clone of the original.

If you need to determine the type of the stored value in a `let` object, you can use the property called `Type` (since `GetType()` will merely return the `let` type itself. This will usually give an informative result, but `let` instances which do not have a value, only stored properties (see below), will return the type of `object`, and empty `let` instances will return `null`.

Instances of `let` are implicitly convertible to any type the can store, which allows re-assigning `let` variables to standard .NET types. For instance, the following code is valid and will work as expected:
```c#
let x = 42;
int y = x;
```
Conversions are as intelligent as possible, which makes code such as this valid as well:
```c#
let x = 1.2;
int y = x; // y is now 1, the value of x rounded to the nearest integer
```
In fact, so is this:
```c#
let x = "Hello";
int y = x; // y is now 5, the length of the string contained in x
```

If you need to access the value stored in a `let` instance, and implicit conversion isn't appropriate for any reason, you can also use the `Value` property, but be warned that its return type is `object`, not the same type that would be returned by the `Type` property.

## Indexing
### Numeric
Any `let` object can be indexed with an `int` (e.g. `x[1]`). All values stored in an array-type `let` instance are also `let` objects themselves (when inserting any variable into an array or to a property, it will be implicitly converted).

Using an `int` index will retrieve values in an array-type `let` instance. Unlike standard .NET arrays, this index is immune to out of bounds issues. `x[-2]` is perfectly valid syntax (it will retrieve an empty `let` object). Accessing a value larger than an array holds will automatically pad the array as needed (you will still get an empty `let` object as a result). You can even use array-style indexing on a non-array variable, which will automatically convert it to an array with the first element set as its former value.

Here are a few examples of how numeric indexing can be used with `let` objects:
```c#
let x = new object[] { 42, "Hello", true }
let y = x[0];      // y is now a `let` object with the value of 42
y = x[-1];         // y is now a `let` object with no value
y = x[4];          // y is now a `let` object with no value,
                   // and x now has 2 extra empty `let` objects in its array
x[-1] = "Sorry";   // This is perfectly valid syntax, but it has no effect
x[6] = "Success!"; // x now contains 7 elements, with an empty let object at index 5
```

There is a `Length` property on all `let` objects which will give the length of their array, if the object *is* an array. If it's not an array, but it has a string as its value, it will give the string Length instead. For numbers it returns the number, and for boolean values it returns 0 or 1 to indicate false or true.

### String
You can also use string values to index a `let` object (e.g. `x["SomeProp"]). These "pseudo-properties" always store other `let` objects (but as with arrays, you can assign values of nearly any type, and they will be automatically converted). Accessing a string index which doesn't yet exist works in a similar fashion to array indexing beyond the current bounds: an empty `let` object is created and stored under that key, allowing it to be retrieved.

There is a `PropertyCount` property on `let` objects which is analogous to `Length`, and gives the number of string-indexed values ("real" properties defined on the `let` class itself are not included in the count). There is also a `Properties` property which enumerates all the string keys currently in use.

### Let
You can also use another `let` object as an index, which will treat the index object as an `int` if it stores an integral value greater than or equal to 0, and less than or equal to `int.MaxValue`, or use its `ToString` equivalent if not.