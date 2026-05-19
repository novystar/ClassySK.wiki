To interact with our classes so far we have needed to create an instance of it first. It's also possible to create methods and fields that are independent of any instance using the ``static`` modifier.

```vb
class example:
    static field exampleField: number
    static method exampleMethod():
        broadcast "i dont belong to any instance!"
```
To access a static field/method you need to refer to the class directly, as they are not accessible from any particular instance.
To retrieve the static version of a class you can use the ``[<class>]`` expression

```vb
set [example]::exampleField to 1
[example]::exampleMethod()
```
Static fields/methods may also be private, and to refer from it inside the class you can either use the ``[class name]`` or ``instance`` expression, as instance technically refers to the static instance of the class. However it's best practice to use the former to avoid confusion
```vb
class example:
    private static field exampleField: string
    static method set(value: string):
        set [example]::exampleField to {_value}
```