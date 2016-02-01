The sidBison instruction set is purposely small, and helps strengthen the abstraction barrier between the user and the Bison program. sidBison depends on the `iBison` system.

##Running sidBison

Given a Flex file `lexer.l` and a Bison file `parser.y`.

    ibison -d parser.y
    flex lexer.l   
    gcc -c -fPIC lex.yy.c
    gcc -shared -o lex.so lex.yy.o

Make sure `LD_LIBRARY_PATH` includes a directory in which `lexer.so` is available.

sidBison can now be run with the bison specification and lexer shared object as arguments.
     
    $sidbison parser.y lex.so


## Example

The `calcparserexample` directory holds an example `Bison 2.3` and `Flex` specification for a calculator written by Satya Kiran Popuri for his [iBison](https://www.cs.uic.edu/~spopuri/ibison.html) program.

It can be compiled as follows:

    $ ibison -d calcparser.y
    $ flex calclexer.l
    $ gcc - -fPIC lex.yy.c
    $ gcc -shared -o lex.so lex.yy.o

It can be run in sidBison as follows

    $ sidbison calcexample/calcparser.y calcexample/lex.so 
      (sidbison) test calcinput


