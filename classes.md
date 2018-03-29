# Classes and inheritance

## Defining classes

Minimal class declaration:

    class Empty

Class with a primary constructor:

    class Person(name: String)

Class with a primary constructor and initialization code:

    class Person(name: String) {
        init {
            // here name can be used
        }
    }

Class with a primary constructor and a property. The property definition can reference parameters
from the constructor:

    class Person(name: String) {
        val key = name.capitalize()
    }

Using the primary constructor to declare and initialize properties with `val` and `var` keywords:

    class Person(val name: String)

## Creating instances

Works as a function call (no need of a `new` keyword):

    val empty = Empty()
    val person = Person("John Doe")

## Defining data classes

Data classes will have `equals()`, `hashCode()`, `toString()` and `copy()` automatically generated,
unless they are explicitly defined in the class:

    data class Person(val name: String = "", val age: Int = 0)


