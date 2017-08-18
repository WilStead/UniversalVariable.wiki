# Methods
The following methods are defined on the `let` class and can be used on any `let` instance.

## Collection methods
The `let` class defines a number of methods which you would normally expect to find on collections, including `Add`, `AddRange`, `Clear`, `Contains`, `CopyTo`, `Find`, `FindAll`, `FindIndex`, `FindLast`, `FindLastIndex`, `ForEach`, `GetRange`, `IndexOf`, `Insert`, `InsertRange`, `LastIndexOf`, `Remove`, `RemoveAll`, `RemoveAt`, `Reverse`, `Sort`, and `TrueForAll`.

Even when a `let` instance is not an array, these methods will all still return an appropriate value. If the object stores a string, then the methods will generally work the way you would expect them to. If the object stores a number or a boolean, the "finding" methods will usually return the value itself if it's a match, while the "adding" methods will convert the variable to an array with its original value as the first element, and allow the addition to proceed, and the "removing" methods will usually set the variable's value to an empty `let` object.

## String methods
The following methods normally found on strings are available for `let` objects: `PadLeft`, `PadRight`, `Split`, `Substring`, `ToLower`, `ToUpper`, `Trim`, `TrimEnd`, and `TrimStart`. When the variable stores an array rather than a string, these methods will operate on the array, with `ToLower` and `ToUpper` being distributed to all members, and `Substring` being equivalent to `GetRange`, while the others work as you expect on an array.

When these methods are called on a `let` instance that contains a number or boolean, these methods will generally have no effect, although calling them is always valid syntax. The exceptions are the "padding" methods, which will convert the object to an array with its first item set to its former value, and then perform the padding operation.

## Number methods
`IsNaN`, `IsInfinity`, `IsNegativeInfinity`, and `IsPositiveInfinity` are all available on any `let` instance (since the static `double` methods will not allow passing a `let` variable, these are intended to avoid unnecessary conversion efforts just to get the information). When called on a `let` object which doesn't store a numeric value, `IsNaN` will return true while the other will return false.

## Conversion methods
Although `let` instances can be implicitly converted to almost any type, some specific conversion methods are available:
* `ToArray` will get an `object[]` with the value(s) of the `let` instance.
* `ToBoolean` will get a boolean equivalent of the `let` instance. Arrays are considered truthy if they have at least one element, numbers are true if non-zero, and strings are truthy if they have a non-zero length and aren't like `"false"`.
* `ToDictionary` will get a `Dictionary<string, object>` with the `let` instance's properties, plus an entry under the key `"Value"` which stores the `let` object's value (if it has one).
* `ToDouble` returns the length of arrays and non-numeric strings (a numeric string like `"42"` will return the converted number), and either 0 or 1 for booleans.
* `ToDynamic` will return an `ExpandoObject` similar to the result of `ToDictionary`.
* `ToObject` will get the same result as the `Value` property.
* `ToString` works as you would expect, and allows passing a string format parameter like the kind you would pass to `double`'s `ToString`, which will be used to format numeric values.

## Copying methods
The `let` class defines `ShallowCopy` and `DeepClone`, both of which do exactly what you would expect from the names.

## Comparison methods
The `CompareTo` and `Equals` methods are provided, and `let` implements both `IEquatable<let>` and `IComparable`.

## Operators
*All* operators are overriden by `let` and will behave as you would expect in most cases. Since they are designed to work on and between any `let` variables regardless of the value they store, some of the less well-defined interactions are described below: