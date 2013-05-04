Modules
=======
Each module (a class implementing *Module* interface) is responsible for different area of MathML conanonicalization. In the present, there are two types of modules. Stream modules implement *StreamModule* interface and perform canonicalization directly on input stream. DOM modules implement *DOMModule* interface and process the document using Document Object Model, [JDOM2](http://www.jdom.org/) *Document* have to be created before execution. *AbstractModule* allows loading default configuration from a property file. *AbstractModuleTest* provides easy way to test modules by comparing desired and real output using [XMLUnit](http://xmlunit.sourceforge.net/).

ElementMinimizer
----------------

MfencedReplacer
---------------

MrowNormalizer
--------------

OperatorNormalizer
------------------

ScriptNormalizer
----------------
