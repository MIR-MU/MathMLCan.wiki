MathMLCan
=========

**MathML Canonicalizer** is a tool which performs canonicalization of MathML expressions. Original version can be found [here](https://mir.fi.muni.cz/mathml-normalization/index.html#mathml-canonicalizer).

Introduction
------------
Goal of this project is to create an application in Java language which
performs canonicalization of mathematical expressions written in 
[MathML](http://www.w3.org/TR/MathML2/) (Mathematical Markup Language).

The output should be canonical form of given MathML document.
This canonicalized form of MathML can then be used for easy decision
if two differently written MathML formulae represent the same expression,
or by MathML search and comparison engines.

Architecture
------------
The functionality of canonicalizer is divided into [**modules**](/formanek/MathMLCan/wiki/Modules). *MathMLCanonicalizer* class can be initialized using XML configuration or manually by adding initialized modules or used with default settings stored in property files. Then it takes input stream with MathML document and produces canonicalized output stream. Class *Settings* provides static helper methods and loads global settings. *MathMLCanonicalization* is the runnable class connecting canonicalizer with command line and graphical interface.

Invocation
----------
```none
Usage: mathmlcan [-c /path/to/config.xml] [-w] [/path/to/input.mathml | /path/to/directory/]...
'-c' <arg>   load configuration file.
'-w'         overwrite given files
'-h'         this text
```
When no input files are given, the GUI will be started.

Contributors
------------
 * [David Formánek](http://github.com/formanek)
   * project leading
   * architecture
   * class for module testing and some tests
   * MfencedReplacer tests and implementation
 * [Jakub Adler](http://github.com/jakubadler)
   * MrowNormalizer tests and implemntation
 * [Jaroslav Dufek](http://github.com/N3xtGeN)
   * OperatorNormalizer tests and implementation
   * ScriptNormalizer tests and implementation
 * [Robert Šiška](http://github.com/RobSis)
   * XML properties loading
   * CLI and GUI
   * ElementMinimizer improvements

Licence
-------
MathMLCan's code is licensed under the terms of the
Apache License, Version 2.0.
