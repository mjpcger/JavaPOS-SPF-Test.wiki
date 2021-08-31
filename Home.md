### (Very) Short instructions:

- Add the src folder to your project. You need jpos version 1.14 or above, JavaFX, Xalan-J 2.7.2 and JavaPOS-SPF (and those jar
 files your service implementations or JavaPOS-SPF need).

- All device classes supported by JavaPOS-SPF are supported.

- ___jcl.dtd___ and ___jpos.xml___ must be in the working directory of the test application. You must add JposEntry tags
for the devices you like to test. You can remove the sample JposEntry if you want.<br>
If you want to use the POSKeyboard sample of the SampleCombiDevice, you must copy the property file
___SampleCombiDevice.Device.properties___ into the working directory as well.<br>
If you want to use a serial connection via the SerialIOJNALinux implementation and the default properties do not work for
yous OS, you must create a ___de.gmxhome.conrad.JNALinux.JnaLinuxSerial.properties___ property file as well.