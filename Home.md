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
