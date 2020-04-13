### Wiki pages will be added later.

(Very) Short instructions:

- Add the src folder to your project. You need jpos version 1.14, JavaFX and Xalan-J 2.7.2 (and those jar
 files your service implementations need).

- Currently, FiscalPrinter and POSPrinter cannot be tested, all other device classes supported by JavaPOS-SPF are supported.

- jcl.dtd and jpos.xml must be in the working directory of the test application. You must add JposEntry tags for the devices you like to test. You can remove the sample JposEntry if you want.