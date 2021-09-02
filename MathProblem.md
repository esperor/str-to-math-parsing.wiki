## stmp::MathProblem
Base class, also main UI class.

public constructors:
```
MathProblem() // creates an empty class object which need initialization
MathProblem(std::string str) // creates an initialized with expression class object, ready to solve
```
public methods:
```
// solves the problem and returns the answer
long double solve()

// either calls solve() or returns the answer if already solved
long double answer()

// returns stmp::Operation object which represents the operation of the expression at the index position 
// (call after solve() or the result is empty object)
Operation getElement(int index) const 

// returns string form of the expression in particular format - in development
std::string getString(Format format = Format::None) const
```