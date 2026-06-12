You can change certain rules & behaviors about a class using the ``options`` section

```ts
class Example:
    options:
        storable: false
```
<br>

---

``storable`` When set to ``false``, variables containing instances of this class will not be saved. (``true`` by default)
##### If you attempt to store a class instance that is marked as not storable an exception will be thrown, this is not a bug please do not report it. (Use {-memory} variables to avoid this)

---

``strict signature enforcement`` Defines how aggressively illegal fields should be cleaned up when the class structure is updated:
- ``true`` fields that cannot convert to their new signature are reset, losing data but strictly adhering to the class structure
- ``false (default)`` fields that cannot convert into the new signature will be left alone. No data will be lost.

---
``external creation`` Defines where an instance of the class can be created using the ``new instance of <class>`` expression:
- ``true (default)`` instances can be created from anywhere
- ``false`` instances can only be created inside methods of that class

---
``private access on create`` Defines whether private fields can be set in a constructor section, outside of the class:
- ``true`` The private access modifier is ignored when defining fields of a new instance
- ``false (default)`` Private fields cannot be set in constructors outside of the class

---
``suppress runtime errors`` Runtime errors from method/field access on that class are suppressed (``false`` by default)

---