Disroop Multi Package Tool

Lets assume we have a project which contains multiple packages A,B,C,D,E,F.

Those packages also need external packages like gtest.

1. I would like to pass this project to the Disroop Multi Package Tool (DMPT)
2. Tell/Configure DMPT with which profiles I want the project to get built
3. define the project version to be built Example ".../1.2.3@disroop/development"
4. Run DMPT for local dev. ."conan autoworkspace create" for clean ci builds


DMPT then sould:
- create a dependency tree for each build profile and package
- find out which required dependencies belong to this project ( in this example A,B,C,D,E,F)
- find out which required dependencies do not belong to this project (in this example gtest)
- find out which of these dependencies must get build for the current profile. 
In dev mode generate a workspace file with editables. Wich one will be root?
- In build mode create a list wich has a correct build order.

Dev Mode in Detail
- In dev mode. Generate the workspace. So the developer can work on all packages of the project by using a plain cmake integration with incremental builds.


More Advanced Features:
Build c



