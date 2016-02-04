


## Programming Computable Functions <a name="Flywheel"> </a>

PCF is a simple typed functional language proposed by Dana Scott in 1969. A lexer and parser for PCF are presented in the `pcfexample` directory. This allows for simple PCF programs to be debugged in `sidBison`.


### Specification

The example flex specification for PCF (`pcf.l`) looks like this:

    %{
    # include "pcf.tab.h"
    # undef yywrap
    # define yywrap() 1

    %}

    %option noyywrap

    blank [ \t]
    word [a-zA-Z][a-zA-Z0-9]*


    %%
    {blank}+
    [\n]+
    0           return ZERO;
    :           return COLON;
    "true"      return TRUE;
    "false"     return FALSE;
    \.          return DOT;
    \(          return LPAREN;
    \)          return RPAREN;
    "fix"       return FIX;
    "zero"      return ZEROFUNC;
    "succ"      return SUCC;
    "pred"      return PRED;
    "if"        return IF;
    "then"      return THEN;
    "else"      return ELSE;
    "fn"        return FN;
    "nat"       return NAT;
    "bool"      return BOOL;
    "->"        return ARROW;
    {word}      return IDEN;
    .           {fprintf(stderr, "Invalid token!\n");}
    
    %%

`pcf.tab.h` is included and is generated using the `ibison -d` option.


The provided grammar spec (`pcf.y`) for PCF looks like this:

	%{

	/* A simple PCF grammar */

	%}

	%token ZERO
	%token TRUE
	%token FALSE
	%token IDEN
	%token FIX
	%token ZEROFUNC
	%token LPAREN
	%token RPAREN
	%token SUCC
	%token PRED
	%token IF
	%token THEN
	%token ELSE
	%token FN
	%token COLON
	%token DOT
	%token NAT
	%token ARROW
	%token BOOL

	%left ARROW
	 
	%%


	m : ZERO
	  | TRUE
	  | FALSE
	  | var
	  | zerofunc
	  | succ
	  | pred
	  | ifelse
	  | fun
	  | app
	  | fix

	fix : FIX LPAREN m RPAREN

	app : LPAREN callfunc argfunc RPAREN

	callfunc : m
	argfunc : m


	tau : NAT
		| BOOL
		| funtau
		| LPAREN funtau  RPAREN

	funtau : tau ARROW tau


	fun : FN var COLON tau DOT m

	succ : SUCC LPAREN m RPAREN

	pred : PRED LPAREN m RPAREN

	zerofunc : ZEROFUNC LPAREN m RPAREN

	var : IDEN

	ifelse : IF m THEN m ELSE m

	%%
	/*

	app : funcexp argexp

	succ : SUCC LPAREN m RPAREN
	pred : PRED LPAREN m RPAREN
	fix : FIX LPAREN m RPAREN

	funcexp : m
	argexp : m

	fix : LPAREN m RPAREN

	func : FN var COLON tau DOT m

	*/
	void yyerror (const char *s)
	{
	fprintf(stderr, "Syntax error: %s\n", s);
	}


The provided input file `pcftest` looks like this:

    fix (fn f: nat -> nat.fn x : nat. if zero(x) then succ(0) else pred (x))


### Compiling

The code can be compiled as follows. Make sure `BISON_PKGDATADIR` points to the iBison src directory.
 
    ibison -d pcf.y
    flex pcf.l
    gcc -c -fPIC lex.yy.c
    gcc -shared -o lex.so lex.yy.o

`pcf.y` and `lex.so` can now be used as arguments to `sidBison`, where `test` can be called on `pcftest`.


