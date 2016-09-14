"LIFO" (last in, first out) 

 that is managed and optimized by the CPU quite closely ->? 

Every time a function declares a new variable, it is "pushed" onto the stack

all of the variables pushed onto the stack by that function

Once a stack variable is freed, that region of memory becomes available for other stack variables


The advantage of using the stack to store variables ->is that memory is managed for you

because the CPU organizes stack memory so efficiently, reading from and writing to stack variables is very fast.

A key to understanding the stack is the notion that when a function exits

To summarize the stack:

- the stack grows and shrinks as functions push and pop local variables
- there is no need to manage the memory yourself, variables are allocated and freed automatically
- the stack has size limits
- stack variables only exist while the function that created them, is running
- very fast access
- don't have to explicitly de-allocate variables
- space is managed efficiently by CPU, memory will not become fragmented
- local variables only
- limit on stack size (OS-dependent)
- variables cannot be resized

