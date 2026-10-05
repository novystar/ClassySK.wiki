### What is a class?
It's a kind of structure that holds it's own values and functions. You can make multiple instances of a class, each with its own data.

```vb
class ExampleClass:
    # still explaining
```

Creating an instance of a class
```vb
set {_myInstance} to new instance of ExampleClass
set {_myInstance} to new ExampleClass
```
<br>

> [!IMPORTANT]
> Class names <ins>must</ins> be written in ``TitleCase`` when referenced in any syntax. This is a pattern level requirement so you may not get a descriptive error.

### Fields?
Fields are part of the class and can hold data, they accept a specified type and can optionally hold default values.
Here is an example of a field

```vb
class Example:
    public counter: integer
```
The ``public`` modifier means we can access this field from anywhere (more on this later).

Now we can access the field like this:
```vb
set {_instance} to new instance of Example
increase {_instance}::counter by 1
```

We can also assign a default value to the field like this:
```vb
class Example:
   public counter: integer = 1
```

[[Next Page|Tutorials: Methods & Access Modifiers]]