I noticed that the sweep phase clears the mark bit on every live object. This works, but it requires an extra write for each object after every garbage collection. I changed this by adding one Boolean to the VM that tells me which value currently means “marked.” After sweeping, I flip that Boolean. All of the old mark values now represent “unmarked,” so my collector does not have to visit every live object just to reset its mark field.

In `c/vm.h`, I added this field to the `VM` structure:
```c
bool gcMark;
```

For `c/vm.c`, I initialized it in `initVM()`:
```c
vm.gcMark = true;
```

Next, I renamed the object field from `isMarked` to `mark` in `c/object.h`:
```c
struct Obj {
  ObjType type;
  bool mark;
  struct Obj* next;
};
```
I used the name `mark` because `true` is not always the value that means marked.

Within `c/object.c`, I initialized each new object with the opposite value of the current GC mark in `allocateObject()`:
```c
object->mark = !vm.gcMark;
```
This made sure that each newly created object started out unmarked.

For `markObject()` in `c/memory.c`, I checked the object against the VM's current mark value:
```c
if (object->mark == vm.gcMark) return;
object->mark = vm.gcMark;
```

Additionally, I kept live objects in `sweep()` whose mark matched the current value and removed the line that reset the mark:
```c
if (object->mark == vm.gcMark) {
  previous = object;
  object = object->next;
}
```

At the end of `collectGarbage()`, I switched the meaning of the mark value:
```c
vm.gcMark = !vm.gcMark;
```

Finally, when removing unused strings, I compared the string's mark against the VM value in `c/table.c`:
```c
if (entry->key != NULL && entry->key->obj.mark != vm.gcMark) {
  tableDelete(table, entry->key);
}
```
I reduced the amount of work done during sweeping because live objects no longer needed their mark field cleared one at a time. The improvement may be small for a short program, but it could matter when the heap contains many objects. The tradeoff is that I compared each mark against `vm.gcMark` instead of simply checking whether the field was true.
