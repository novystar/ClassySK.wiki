> [!WARNING]
> Class hints will be removed in the next update as they will be made 90% redundant and massively increase parse complexity.


Take this example:
```vb
class RandomGenerator:
    public min: integer
    public max: integer

    public getRandom() :: integer:
        return random integer between self::min and self::max
```
```vb
set {_gen} to new instance of RandomGenerator:
    min: 1
    max: 15

set {_number} to {_gen}::getRandom()
```
As a skripter, you can easily tell what ``{_gen}`` is supposed to be since you just set it on the previous line. But ClassySK has no idea until the expression actually runs which can create issues when you want to plug a method call into other expressions and functions since the type/plurality information is unknown.
<br>

In practice, the addon can usually work out what method it should be targeting before it runs, and should play nice in most cases. But in the event that you have identical method signatures across multiple classes with different return types, it can't know for certain what type and plurality to report so it falls back on safe values which might not play well with a lot of expressions.
<br>

#

Class hints are designed to help with this. You can optionally include the target class name to hint to the parser what class it should be checking.
```vb
return {_gen}<RandomGenerator>::getRandom()
```
This also works as an implicit type check, aborting the method call and producing a runtime error if the given instance doesn't match
<br>

You can also do the opposite by leaving the class name empty to bypass the signature guessing stage and force runtime validation. This behavior is intended to help with debugging, since it assures consistent behavior and direct field access when the instance signature doesn't match the class.
```vb
set {_number} to {_gen}<>::getRandom()
```