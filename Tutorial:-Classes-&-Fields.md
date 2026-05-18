### What is a class?
It's best described a special structure that has it's own values and functions. You can make multiple instances of a class, each with its own data. Or simply use it for organization by referring to it in the ``static`` context (more on this later).

```vb
class exampleClass:
    # still explaining
```

You can create an instance of a class like this:
```vb
set {_myInstance} to new instance of exampleClass
```
<br>

### Fields?
Fields are part of the class and can hold data, they accept a specified type and can optionally hold default values.
Here is an example of a field

```vb
class team:
    field members: players
```

Now we can access the field like this:
```vb
add player to {_team}::members
```
If we tried to insert the incorrect type (e.g. a number) into this field, it would throw a runtime warning. This is because unlike similar addons, ClassySK evaluates the field at runtime making no attempt to ensure type safety at parse time. This was an intentional design decision to give users more freedom, but it means you should be more careful.
<br>

You can assign a default value to the field meaning if it hasn't yet been changed, it will fallback to said value rather than \<none\>
```vb
class example:
    field counter = 1
```