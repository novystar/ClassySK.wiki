
> [!NOTE]
> Some of this info is from an [upcoming PR](https://github.com/novystar/ClassySK/pull/5) that adds inheritance. As this is nearing completion, I've decided to write some docs.
> So some of the information here isn't relevant to current releases.

#

### ``public``
Applicable to: ``Fields``, ``Methods``

Can be accessed from anywhere regardless of context.

#

### ``protected``
Applicable to: ``Fields``, ``Methods``

Protected fields and methods are private unless accessed from a class that inherits it or from any implementing methods in an anonymous instance. Protected fields can also be set by key in the ``new instance`` section.

#

### ``private``
Applicable to: ``Fields``, ``Methods``

This is the strictest access type. Private fields and methods can only be accessed from within the exact class they were defined in.

#

### ``static``
Applicable to: ``Fields``, ``Methods``

Static means that a field/method is scoped into a particular class, but does not belong to any particular instance. 
Instead of specifying an instance in the call, you just write the class name. For example: ``ClassName::methodName()``

#

### ``override``
Applicable to: ``Methods``

When extending a class, use this keyword to specify methods you want to override the behavior of. It will error if a method would override but does not have this keyword.

#

### ``abstract``
Applicable to: ``Methods``

An abstract method is one that has been left unimplemented and should be overridden by future inheritors. You have to re-declare the abstract method on the new class if it should not be implemented yet. Classes containing unimplemented abstract methods can't have new instances created directly. But you can implement the methods as an anonymous class from the new instance section.

#

### ``const``
Applicable to: ``Fields``

Constant fields can only be defined as default values or in the new instance section when creating an instance. After this they can't be set anymore.

#

### ``final``
Applicable to: ``Classes``, ``Methods``

Final methods cannot be overridden by inheritors, regardless of access type. Final classes can't be extended at all.