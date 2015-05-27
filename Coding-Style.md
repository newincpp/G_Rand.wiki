### Coding Style

# general:
* Write your file names in camelCase (without upper-case as the first character)
* .hh for headerfiles, .h are allowed but reserved to explicitly say that you are writing C-code 
* .cpp for source files, for some reason .c can be allowed
* .
* I accept other language (if you want to make a binding)
* Minimise the number of #include (when you can put it in the cpp file)

# Symbols
* Do not declare a class in private inside another class, declare it in a C++ file
* Every class that will be directly used by the final user of G_Rand need to be in the namespace GRand
* Every class that will be directly user by the final user need to begin with a upper-case
* Any symbol that the user should not see should begin with a _
* Every #define should be in CAPSLOCK with words separated by _
* function arguments should end with _
* private must be written at the _beginning_ of the class declaration 
* public must be written at the _end_ of the class declaration


## in writing...