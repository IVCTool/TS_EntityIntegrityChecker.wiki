The test validates the integrity of Base Entities instances published by the System under Test (SuT). The information validated is based on a shared pre-defined scenario between both the IVCT_TestRunner and the SuT. The currently in use scenario describes multiple base entities taken from the GRIM-RPR standard which are then loaded through a csv file.

The TestSuite is divided in three test cases. Each test case follows the same workflow but validates different element of an Entity. The elements that will be validated in those TestCases are the EntityIdentifier, the EntityType and the initial Spatial attribute.


The TestCase flow is as follows: 

The SuT needs to connect to the federation and publish every entity in the scenario document. The SuT must also be able to reflect EntityIdentifier, EntityType and Spatial attribute requests. The simulated system under test does the following steps before the execution of the test: 


1) The SuT connects to the federation.
2) The SuT registers publishing of the Base Entities and the following attributes: EntityIdentifier, EntityType and Spatial in accordance to the Federation Object Model (FOM).
3) The SuT reads the scenario document and publishes the generated base entity instances listed in the scenario document.

The test flow is the same for each TestCase and is described in figure 1:
 
![Swim lane diagram showing how the parts interact.](https://github.com/MSG134/TS_EntityIntegrityChecker/blob/master/wiki/ts_entityintegrity_swim_lanes.png)
Figure 1: Data flow during a test
1) An operator starts the TestCase using the GUI or the UI then the TestRunner executes the TestCase.
2) TestRunner registers the subscription to BaseEntity and the following attributes: EntityIdentifier, EntityType and Spatial.
3) TestRunner discovers the Entities. The federation returns the BaseEntity handles.
4) For each Entity in the system the TestRunner requests all its attributes.
5) The SuT provides the requested attributes.
6) TestRunner reads the scenario document and validates that all the entities requested respect the scenario document.
7) Enact judgment.

Spatial attributes depend on the type of the dead reckoning algorithm chosen. The spatial attributes have been implemented only for the most used algorithms DRM_FPW and DRM_RVW. The SuT needs to be connected to the federation the whole time the test is run.

