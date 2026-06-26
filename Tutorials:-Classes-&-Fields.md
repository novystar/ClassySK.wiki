### What is a class?
It's a kind of structure that holds it's own values and functions. You can make multiple instances of a class, each with its own data. Or simply use it for organization by referring to it in the ``static`` context (more on this later).

```vb
class ExampleClass:
    # still explaining
```

You can create an instance of a class like this:
```vb
set {_myInstance} to new instance of ExampleClass
```

> [!IMPORTANT]
> Class names **must** be written in ``TitleCase`` when referenced in any syntax

### Fields?
Fields are part of the class and can hold data, they accept a specified type and can optionally hold default values.
Here is an example of a field

```vb
class Team:
    public members: players
```
The ``public`` modifier means we can access this field from anywhere (more on this later).

Now we can access the field like this:
```vb
set {_team} to new instance of Team
add player to {_team}::members
```
If we try to insert the incorrect type (e.g. a number) into this field, it would throw a runtime error. This is because the field is evaluated at runtime making no attempt to ensure type safety at parse time. This was a design decision to give users more freedom but it means you should be more careful.
<br>

You can assign a default value to the field like this:
```vb
class Example:
   public counter: integer = 1
```

[[Next Page|Tutorials: Methods & Access Modifiers]]