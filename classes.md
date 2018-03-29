# Classes and inheritance

## Defining classes

Minimal class declaration:

```kotlin
    class Empty
```

Class with a primary constructor:

```kotlin
    class Person(name: String)
```

Class with a primary constructor and initialization code:

```kotlin
    class Person(name: String) {
        init {
            // here name can be used
        }
    }
```

Class with a primary constructor and a property. The property definition can reference parameters
from the constructor:

```kotlin
    class Person(name: String) {
        val key = name.capitalize()
    }
```

Using the primary constructor to declare and initialize properties with `val` and `var` keywords:

```kotlin
    class Person(val name: String)
```

## Creating instances

Works as a function call (no need of a `new` keyword):

```kotlin
    val empty = Empty()
    val person = Person("John Doe")
```

## Defining data classes

Data classes will have `equals()`, `hashCode()`, `toString()` and `copy()` automatically generated,
unless they are explicitly defined in the class:

```kotlin
    data class Person(val name: String = "", val age: Int = 0)
```

## Defining generic classes

Classes may have type parameters:

```kotlin
    class Box<T>(t: T) {
        var value = t
    }
```

The type has to be provided when creating an instance:
```kotlin
    val box: Box<Int> = Box<Int>(1)
```

Unless it can be inferred from the argument:
```kotlin
    val box = Box(1)
```
