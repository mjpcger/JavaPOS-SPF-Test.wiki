### (Very) Short instructions:

- Add the src folder to your project. You need JavaPOS version 1.16 or above, JavaFX, and JavaPOS-SPF (and those jar
 files your service implementations, JavaPOS-SPF or jpos need). In addition to the dependencies described [here](https://github.com/mjpcger/JavaPOS-SPF/wiki/Overview), you need Xalan-J as well. You find the corresponding jar file [here](https://repo1.maven.org/maven2/xalan/xalan/2.7.3/xalan-2.7.3.jar). However, as long as JavaPOS 1.16 is not officially supported, you can used the snapshots as specified in the JavaPOS-SPF wiki as workaround. Starting with release 3.0.2, Jpos116Dummy.jar will be again delivered with JavaPOS-SPF. It can be used to make any JavaPOS version 1.15 implementation compatible to version 1.16, which allows to use it in combination with JavaPOS-SPF and JavaPOS-SPF-Test.

- All device classes supported by JavaPOS-SPF are supported.

- ___jcl.dtd___ and ___jpos.xml___ must be in the working directory of the test application. You must add JposEntry tags
for the devices you like to test. You can remove the sample JposEntry if you want. A description of jpos properties that can be specified in all services implemented on base of JavaPOS-SPF can be found [here](https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/de/gmxhome/conrad/jpos/jpos_base/JposBaseDevice.html). To find the description of additional jpos properties that can be specified for the sample services, navigate to the [JavaPOS-SPF JavaDoc](https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/index.html), click on the corresponding **Sample** link (e.g. **[SampleFiscalPrinter](https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/SampleFiscalPrinter/package-summary.html)**) and the corresponding **Device** link (for the SampleFiscalPrinter, you find it [here](https://mjpcger.github.io/JavaPOS-SPF/JavaDoc/SampleFiscalPrinter/Device.html)).<br>
If you want to use the POSKeyboard sample of the SampleCombiDevice, you must copy the property file
___SampleCombiDevice.Device.properties___ into the working directory as well.<br>
If you want to use the RFIDScanner sample of the SampleDummyDevice module, you can specify tag ID and user data of RFID labels to be simulated
in __RFIDScannerSampleTags.txt__. One line per RFID label, line separator can be CR, LF, CR LF or LF CR. Each line consists of pairs of hexadecimal values, where the first value of each pair represent a tag ID and the following value the corresponding userdata. Values are separated each by one space.<br>
If you want to use a serial connection via the SerialIOJNALinux implementation and the default properties do not work for
yous OS, you must create a ___de.gmxhome.conrad.JNALinux.JnaLinuxSerial.properties___ property file as well.<br>
 If you plan to test a service implementation of an ElectronicValueRW device, and if you need to test ElectronicValueRW methods
 that need an Object type parameter that is not a String, you need a jar file that contains a class factory for such an Object as well.
There are two opportunities: A class with a constructor that consumes one String parameter or a static method with one String parameter that
returns an Object of the required type. 
