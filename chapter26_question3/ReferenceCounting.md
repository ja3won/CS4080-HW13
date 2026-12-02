I chose reference counting because it is simpler to add to the current garbage collector than a moving collector. Reference counting stores how many active references point to each object. When the count reaches zero, the object can be freed immediately instead of waiting for the next garbage-collection cycle. As such, I kept the existing mark-sweep collector as a backup. Reference counting cannot collect cycles, such as two objects that point to each other. Keeping mark-sweep allows the interpreter to clean up those cycles later.

Within `c/object.h`, I added a counter to the base object structure:

```c
struct Obj {
  ObjType type;
  bool isMarked;
  int references;
  struct Obj* next;
};
```

I also declared two helper functions:

```c
void retainObject(Obj* object);
void releaseObject(Obj* object);
```

For `c/object.c`, I started every object with one reference in `allocateObject()`:
```c
object->references = 1;
```

As for changes in `c/memory.c`, I added these simple reference-counting functions:
```c
void retainObject(Obj* object) {
  if (object != NULL) object->references++;
}

void releaseObject(Obj* object) {
  if (object == NULL) return;

  object->references--;
  if (object->references == 0) {
    freeObject(object);
  }
}
```

Finally, I used `retainObject()` whenever I stored an object in another object or in a VM root. I used `releaseObject()` whenever one of those references was removed. For example:
```c
retainObject((Obj*)function->name);
releaseObject((Obj*)function->name);
```
The exact retain and release calls would need to be added anywhere the interpreter creates or removes an object reference, including tables, closures, globals, and instances.

Reference counting can free objects as soon as their reference count reaches zero. However, it cannot clean up reference cycles, so I kept mark-sweep as a backup. The tradeoff is that every object reference requires extra increment and decrement operations.