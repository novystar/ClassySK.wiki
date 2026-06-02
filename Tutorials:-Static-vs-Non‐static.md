To interact with our classes so far we have needed to create an instance of it first. It's also possible to create methods and fields that are independent of any instance using the ``static`` modifier.

```vb
class example:
    public static exampleField: number
    public static exampleMethod():
        broadcast "i dont belong to any instance!"
```
To access a static field/method you need to refer to the class directly, as they are not accessible from any particular instance. Since static access is literal, the full method is evaluated at parse time, just like a function would.

```vb
set example::exampleField to 1
example::exampleMethod()
```
Static fields/methods may also be private; the instance expression does not apply here so we use the class name.
```vb
class example:
    private static exampleField: string
    public static setField(value: string):
        set example::exampleField to {_value}
```