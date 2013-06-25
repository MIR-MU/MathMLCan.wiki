Modules
=======
Each module (a class implementing *Module* interface) is responsible for different area of MathML canonicalization. In the present, there are two types of modules. Stream modules implement *StreamModule* interface and perform canonicalization directly on input stream. DOM modules implement *DOMModule* interface and process the document using Document Object Model, [JDOM2](http://www.jdom.org/) *Document* have to be created before execution. *AbstractModule* allows loading default configuration from a property file. *AbstractModuleTest* provides easy way to test modules by comparing desired and real output using [XMLUnit](http://xmlunit.sourceforge.net/).

ElementMinimizer
----------------

MfencedReplacer
---------------
DOM module replacing all ocurrences of `mfenced` elements. Fenced formulae are converted to `mrow` elements, containing delimiters and separators (from `mfenced` attributes) in `mo` elements. Inner content is placed into another `mrow` element. Module can be configured not to add `mrow` outside and inside or your own fixed or default parentheses and separators for fenced expressions can be specified.

MrowNormalizer
--------------

OperatorNormalizer
------------------

ScriptNormalizer
----------------
