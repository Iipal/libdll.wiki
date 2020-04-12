- [Functions](https://github.com/Iipal/libdll/wiki/Functions)
- [Types](https://github.com/Iipal/libdll/wiki/Types)
- [Bits](https://github.com/Iipal/libdll/wiki/Bits)

## Note:
libdll provide it's own **Garbage Collector** via `atexit(3)`. Do not use `_exit` or `_Exit` if you don't free all dll_init-alized lists
