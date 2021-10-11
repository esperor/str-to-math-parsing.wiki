## str-to-math-parsing library (stmp)
As readme says, it is a dll project which can be used as a string to math parsing library. It is basically divided into two classes: [Operation](https://github.com/Pere-Strelka/str-to-math-parsing/wiki/Namespace-stmp#stmpoperation) and [MathProblem](https://github.com/Pere-Strelka/str-to-math-parsing/wiki/Namespace-stmp#stmpmathproblem). The first represents an operation or a function and the second represents the whole math expression using a vector of Operation objects.
The library uses only standard c++ lib's containers and functions.
C++ 14 is used.

Also, you can change keywords for functions in stmpLib.h header - there is std::map for functions and operations.