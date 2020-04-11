### Synopsis:
```c
dll_t *dll_dup(const dll_t *restrict dll,
    size_t start,
    size_t n);
```

### Description:
Creating a duplicate list with at most `n` objects from `dll` list, starting from `start` indexed object

### Return value:
Pointer to new duplicated list otherwise NULL if:
 - `dll` is NULL
 - failed to allocate memory for new list
 - if `DLL_BIT_EIGN` is not specified:
   - list `dll` hasn't any objects
   - object with index `start` doesn't exit in `dll` list
   - failed to duplicate at least 1 object