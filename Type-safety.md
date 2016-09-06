In computer science, type safety is the extent to which a programming language discourages or prevents type errors.


C++[edit]
Some features of C++ that promote more type-safe code:
The new operator returns a pointer of type based on operand, whereas malloc returns a void pointer.
C++ code can use virtual functions and templates to achieve polymorphism without void pointers.
Preprocessor constants (without type) can be rewritten as const variables (typed).
Preprocessor macro functions (without type) can be rewritten as inline functions (typed). The flexibility of accepting and returning different types can still be obtained by function overloading.
Safer casting operators, such as dynamic cast that performs run-time type checking.