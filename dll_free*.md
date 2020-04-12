### Synopsis:
```c
bool dll_free(dll_t *restrict *restrict dll);
bool dll_freeobj(dll_obj_t *restrict *restrict dll_obj);
```

### Description:
- `dll_free`: Delete and free all objects and list via [dll_popfront](https://github.com/Iipal/libdll/wiki/dll_pop*)
- `dll_freeobj`: Free given object. This function execute `fn_del` if its was setted-up in [dll_new](https://github.com/Iipal/libdll/wiki/dll_new)\[dll_push*](https://github.com/Iipal/libdll/wiki/dll_push*)

### Return value:
`true` when object\list deleted otherwise `false` if:
 - `dll` or `dll_obj` is NULL
 - list `dll` hasn't any objects