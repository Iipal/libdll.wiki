## dll_t
```c
typedef struct s_dll_obj {
	struct s_dll_obj *restrict	next;
	struct s_dll_obj *restrict	prev;
	void *restrict	data;
	size_t	data_size;
	f_dll_obj_data_del	del;
	dll_bits_t	bits;
} __attribute__((aligned(__BIGGEST_ALIGNMENT__))) dll_obj_t;
```

## dll_obj_t
```c
typedef struct s_dll {
	dll_obj_t *restrict	head;
	dll_obj_t *restrict	last;
	size_t	objs_count;
	dll_bits_t	bits;
} __attribute__((aligned(__BIGGEST_ALIGNMENT__))) dll_t;
```

## dll_bits_t
```c
typedef unsigned int dll_bits_t;
```

## f_dll_obj_handler
```c
typedef int (*f_dll_obj_handler)(const void *restrict);
```

## f_dll_obj_handler_index
```c
typedef int (*f_dll_obj_handler_index)(const void *restrict, size_t);
```

## f_dll_obj_data_del
```c
typedef void (*f_dll_obj_data_del)(void *restrict);
```