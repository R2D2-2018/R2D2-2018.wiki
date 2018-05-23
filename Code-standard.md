## General rules

### No magic values
All values, other than 0 and 1 in standard cases, must be explained.

If a piece of code must be disabled for some temporary reason, use #ifdef with a meaningful name,
like

` #ifndef FOO_BAR`

` #define FOO_BAR`

 `. . .`

 `#endif`


This requirement (and all others) do not apply to temporary code that is not part of a deliverable.

## Layout
### Indentation
For each indent 4 spaces will be used.

### Headers
All headers wil start with the following header guards:
```
#ifndef HEADER_HPP
#define HEADER_HPP
[CODE]
#endif // HEADER_HPP
```

### ASCII
A source fill must contain only printable ASCII characters.

### Line length
The line lengths must be limited to 132 characters.

### Full bracing
The body of a loop (for, while, or do-while) and if statement must be enclosed in parenthesis, 
except when an else clause contains only an if statement.
```
while (true){
   do_something();
}
```
```
if( a > b ){
 max = a;
} else {
 max = b;
}
```

### Using and namespaces
All modules will be placed in their own namespace.
```using namespace``` is forbidden. ```Using``` is only used instead of ```typedef```.

### No ```#define```
The usage of defines outside of header guards is not allowed. Anything that would use a ```#define``` should be using ```constexpr``` or be made into an ```enum``` class.

## Architecture
The main function will be made as clean as is possible. The accesibility of functions and variables in classes will be private by default.

## Naming
- Header defines will be named with underscores all uppercase with _HPP postfix "FOO_BAR_HPP"
- Files will be named with underscores without capitals "foo_bar.cpp"
- Classes will be named with PascalCase "FooBar"
- Objects will be named with camelCase  "fooBar"
- Functions will be named with camelCase "fooBar" 
- Variables will be named with camelCase "int fooBar" 
- Namespaces will be named with PascalCase "FooBar"

## Readability
All names will be made as descriptive as possible.
All functions should be as short as possible, no function will be longer than 40 rows.
Whenever an acronym is used for e.g a variable, this should be documented with a doxygen inline comment.

## General Quality
There will be no spelling errors in names of files, classes or objects

# Comment requirements
### English
All comments must be in English.

### File header
Each file must have a comment header that states at least the following:  
```
/**
 * @file
 * @brief     INSERT A DESCRIPTION HERE
 * @author    INSERT YOUR NAME HERE
 * @license   See LICENSE
 */
```

### Comment content
Comments must focus on why a piece of code does what it does, not how it does it.

### Use ///<
All doxygen inline comments will be ///<

```
///< Comment explaining an acronym
```

For functions use this documentation in the header  
```
/**
 * @brief Short description of foo
 * [BLANK]
 * description of foo
 * [BLANK]
 * @param[in]     a    What is the input for the function
 * @return What will the function return
 */
int foo(int a);
```