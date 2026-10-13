An abstract class is a class that primarily exists to be extended and can contain incomplete behavior. Within one you can define ``abstract`` methods which will error if not overridden by the inheritor.

```ts
abstract class Animal:
	public abstract makeNoise()

class Pig extends Animal:
	public override makeNoise():
		broadcast "oink"
```

Animal can't be created directly without its methods being implemented, but we can create an instance of ``Pig``.
```ts
set {_animal} to new Animal # error :(

set {_pig} to new Pig
{_pig}::makeNoise() # oink
```

Now creating a whole class structure to extend this template can be annoying.