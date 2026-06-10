You can change certain rules & behaviors about a certain class using the ``options`` section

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