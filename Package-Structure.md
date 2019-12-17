The package structure is inspired by the published test cases on the MSG-134 GitHub. However, an effort toward reusability of the main components has been done. The code base is separated into 3 projects and one folder: IVCT_HLA_BaseEntity, EntityAgent, TS_EntityIntegrityChecker and the folder IVCT_Runtime. 

The project TS_EntityIntegrityChecker contains the core components to execute the test, the package tc_integritycheck contains the test cases for each validated attribute. The second package tc_lib_integritycheck, contains the necessary tools to interact with the federation. The project relies on the IVCT_HLA_BaseEntity to get the data from the HLA federation and then compare it within each test class.  Finally, the IVCT_Runtime folder contains the entire configuration for the EntityAgent and the IVCT_Framework to run. Refer to the accompanying code and to figure 2 for a detailed view of the dependencies, code and package structure.

![package diagram](https://github.com/MSG134/TS_EntityIntegrityChecker/blob/master/wiki/packages.png)
Figure 2: Package structure for the TS_EntityIntegrityChecker project
