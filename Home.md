>Bison is a general-purpose parser generator that converts an annotated context-free grammar into a deterministic LR
>or generalized LR (GLR) parser employing LALR(1) parser tables. As an experimental feature, Bison can also generate
>IELR(1) or canonical LR(1) parser tables. Once you are proficient with Bison, you can use it to develop a wide range of
>language parsers, from those used in simple desk calculators to complex programming languages.- [GNU Bison](https://www.gnu.org/software/bison/)



Real-world Bison specifications are often very large. Much like any other language, larger specifications create greater room for programmer error. As a result, while generated parsers may accept input, they often do not behave in a way intended by programmers. Debugging these machine-generated parsers is a non-trivial task. While Bison provides error messaging in terms of the underlying parser implementation, it is not easy to examine the **semantics** of a specification.
A user needs to be familiar not only with the specified grammar, but also LR parsing to correct errors in their code.

**Stepwise Interactive Debugger for Bison** is a step-through debugger that allows a user to debug a Bison 2.3 specification at the grammar level. The ultimate goal of this project is to simplify the parser-generation process for programmers who are not well-versed with the underlying implementation.

*sidBison* is built on top of Satya Kiran Popuri's [iBison](www.cs.uic.edu/~spopuri/ibison.html) interactive debugging mechanism.