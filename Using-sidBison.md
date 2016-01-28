The sidBison instruction set is purposely small, and helps strengthen the abstraction barrier between the user and the Bison program. sidBison depends on the `iBison` system.

##Running sidBison

Given a Flex file `lexer.l` and a Bison file `parser.y`.

    ibison -d parser.y
    flex lexer.l   
    gcc -c -fPIC lex.yy.c
    gcc -shared -o lex.so lex.yy.o

Make sure `LD_LIBRARY_PATH` includes a directory in which `lexer.so` is available.

sidBison can now be run with the bison specification and lexer shared object as arguments.
     
    sidbison parser.y lex.so

## Current instruction set

1. `crule`: Returns the current rule being parsed in the bison specification.
2. `steprule` : Steps to the next rule in the iBison specification
3. `str`: Helps identify the current position in the entire parsing process.
4. `br` : Allows the user to break when a particular token is encountered.
5. `step`: Steps to the next step taken by the parser
6. `rulepos`: Identifies the position of the `.` in the rule being parsed. 
7. 'test <filename>`: Accepts the file to be debugged.
