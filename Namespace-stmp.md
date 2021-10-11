## stmp::MathProblem
Base class, also main UI class.

public constructors:
```
// creates an empty class object which needs initialization through setExpression()
MathProblem()

// calls setExpression()
MathProblem(std::string str) 
```
public methods:
```
// solves the problem and returns the answer
long double solve()

// either calls solve() or returns the answer if already solved
long double answer()

// clears all the operations and initializes the object with new string which is getting immediately parsed
void setExpression(std::string str)

// returns stmp::Operation object which represents the operation of the expression at the index position 
// (call after solve() or the result is empty object)
Operation getElement(int index) const

// returns last operation (there is no protection)
Operation getLastElement() const

// returns string form of the expression in particular format - in development
std::string getString(Format format = Format::None) const
```

## stmp::Operation
A class that represents a single operation via stmp::Operator, int pointing to another Operation's object and/or number. Has only one getter atm:
```
Operator getOperator() const
```

## stmp::Format
Enum class:
```
// No format is applied
stmp::Format::None

// Only adds spaces before and after operations
// turns 'sqrt(8*9)-pow(2,2)' into 'sqrt(8 * 9) - pow(2,2)'
stmp::Format::SpacesOnly

// Applies the previous format and also replaces negate with '-'
// turns 'negate(2+7*2)' into '-(2 + 7 * 2)'
stmp::Format::SpacesAndNoNegate
```
