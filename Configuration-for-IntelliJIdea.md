
After checking out from Github, create a new project from IntellijIdea as follows:

<ul> <li/> Create a new project via <i>File -> New -> Project from existing source</i>

* Select the git repository folder

* Select _Create project from existing source_. If you do not want to have Idea project files
 within repository, adjust _Project location_ to be outside the repository.

* Select JDK of your choice. Version must be &ge; 6, but should be &ge; 8 because the standard jar files for jpos version 1.15 will be generated with version 8 as well.

* Leave all other options unchanged, press _Next_ and _Finish_.
<li/> Adjust project structure via <i>File -> Project Structure...</i>

* Add the following libraries to module _JavaPOS-SPF-Test_:
<ul><ul>
<li/> Jpos 1.16: As long as not officially available, add Jpos11.Dummy.jar. It must be specified above jpos 1.15 to overwrite some classes.
<li/> Jpos 1.15: javapos-1.15.1.jar
<li/> Xerces 1.2.3: xerces-1.2.3.jar
<li/> JavaFX 11: javafx-swt.jar, javafx.base.jar, javafx.controls.jar, javafx.fxml.jar, javafx.graphics.jar, javafx.media.jar, javafx.swing.jar, javafx.web.jar
<li/> JavaPOS-SPF (if used for device service implementation): JavaPOS-SPF.jar
<li/> Log4pos 1.0.1: Log4pos.jar
<li/> Jar files used by device services to be tested, e.g. for sample present in jpos.xml: e.g. SampleCoinDispenser.jar
</ul>
<li/> To generate a jar file, add artifact via <i>Add Artifacts -> jar -> From modules with dependencies</i>:
<ul>
<li/> Main class: <i>Main (SPF_Test)</i>,
<li/> Select <i>Copy to the output directory and link via manifest</i>.
</ul>
</ul>
<li/> The run configuration should be adjusted via <i>Run</i> or <i>Debug -> Edit configurations</i>:
<ul>
<li/> First, select <i>Create new Application configuration</i>,
<li/> Main class: <i>Main (SPF_Test)</i>,
<li/> VM options: <i>--module-path <JavaFX-path>/lib --add-modules=javafx.controls,javafx.fxml</i>,
<li/> Working Directory: <i>Should be outside the git repository</i>.
<li/>
</ul>
</ul>

* Copy _xpos.xml_ and _jcl.dtd_ to working directory.

* Run or Debug using just created configuration.
 