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


