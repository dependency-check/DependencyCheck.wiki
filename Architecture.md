DependencyCheck is made up of four main components:
* Engine: this is the main controller that runs the other components listed below in the correct order
* Scanner: this walks the files and directories specified by the "-scan" command line parameter and collects any file for which we have an Analyzer that can process it. These files are the base of a Dependency object.
* Analyzer: the core functionality of the application - analyzers process the dependencies adding information, if the can, to the Dependency object. The information added can be Evidence, Identifiers, or Vulnerabilities (discussed below).
* Report Generator: generates reports about the dependencies identifed by the Analyzers - reports are based on Velocity Templates

-more to come-