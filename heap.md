힙 영역 : 할당해야 할 메모리의 크기를 프로그램이 실행되는 동안 결정해야 하는 경우(런 타임때) 유용하게 사용되는 공간




you must use malloc() or calloc() in C

you are responsible for using free() to deallocate that memory once you don't need it any more

If you fail to do this, your program will have what is known as a `memory leak`


- variables can be accessed globally

- no limit on memory size

- (relatively) slower access

- no guaranteed efficient use of space, memory may become fragmented over time as blocks of memory are allocated, then freed
- you must manage memory (you're in charge of allocating and freeing variables)

- variables can be resized using realloc()
