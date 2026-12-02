On my computer, which uses a 64-bit processor, the original `Obj` header takes **16 bytes**. The pointer takes 8 bytes, and the `type` and `isMarked` fields take a few more bytes. The compiler also adds padding so that the pointer is properly aligned.

The header could be made smaller by storing all three values inside one 64-bit integer. The object pointer uses the lower 48 bits, the mark flag uses one bit, and the object type uses the highest byte.
```c
#include <stdint.h>
#include <stdbool.h>

typedef enum {
  OBJ_STRING,
  OBJ_FUNCTION,
  OBJ_NATIVE
} ObjType;

typedef struct sObj Obj;

struct sObj {
  uint64_t header;
};

#define TYPE_SHIFT 56
#define MARK_SHIFT 48
#define POINTER_MASK 0x0000ffffffffffffULL

static inline ObjType getType(Obj* object) {
  return (ObjType)(object->header >> TYPE_SHIFT);
}

static inline bool getMark(Obj* object) {
  return (object->header >> MARK_SHIFT) & 1;
}

static inline Obj* getNext(Obj* object) {
  return (Obj*)(object->header & POINTER_MASK);
}

static inline void setMark(Obj* object, bool marked) {
  object->header = (object->header & ~(1ULL << MARK_SHIFT)) | ((uint64_t)marked << MARK_SHIFT);
}

static inline void setNext(Obj* object, Obj* next) {
  object->header = (object->header & ~POINTER_MASK) | ((uint64_t)next & POINTER_MASK);
}

static inline void initHeader(Obj* object, ObjType type, Obj* next) {
  object->header = ((uint64_t)type << TYPE_SHIFT) | ((uint64_t)next & POINTER_MASK);
}
```
This changes the header size from 16 bytes to 8 bytes, cutting it in half. The tradeoff is that reading or changing a field now requires masking and shifting bits. That is slightly slower than accessing a normal struct field. However, the `next` pointer and mark flag are mostly used by the garbage collector, so the cost should be small. The type is used more often, so packing it could have a more noticeable effect during normal execution. Overall, I would use the compact version if reducing memory usage is more important than getting the absolute fastest field access. For a small interpreter, the original struct is easier to understand, while the packed version saves memory when many objects are allocated.