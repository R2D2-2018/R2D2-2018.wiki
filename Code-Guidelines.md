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
For each indent tabs should be used.

### ASCII
A source fill must contain only printable ASCII characters.

### Line length
The line lengths must be limited to 80 characters.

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


## Architecture
-

## Naming
- Files will be named with dasheds without capitals "foo-bar.cpp"
- Classes will be named with PascalCase "FooBar"
- Objects will be named with 
- Functions will be named with camelCase "fooBar" 
- Variables will be named with camelCase "int fooBar" 

## Readability
- 

## General Quality
- Should not contain spelling errors in names of files, classes or objects

# Comment requirements
### English
All comments must be in English.

### File header
Each file must have a comment header that states at least the following:  
`/**`  
 `* \file`  
 `* \brief     INSERT A DESCRIPTION HERE`  
 `* \author    INSERT YOUR NAME HERE`  
 `* \copyright Copyright (c) 2018, The R2D2 Team`  
 `* \license   See LICENSE`  
 `*/`  

### Comment content
Comments must focus on why a piece of code does what it does, not how it does it.

### Use // or ///
The // style comments must be used or /// for a doxygen comment if the comment is one line.

For functions use this documentation in the header  
`/**`  
 `* \brief Short description of foo`  
 `* [BLANK]`  
 `* description of foo`  
 `* [BLANK]`  
 `* \param[in]     a    What is the input for the function`  
 `* \return What will the function return`  
 `*/`  
`int foo(int a);`  

## Credits
Ooijen, W. (2014, 30 september). TI C++ Software Rules. Refered to on 8 februari 2018, from https://cursussen.sharepoint.hu.nl/fnt/36/TCTI-V2THDE-16/Studiemateriaal/2015-2016-TI-C++-software-rules-1-0.pdf