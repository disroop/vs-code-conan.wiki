Disroop Multi Package Tool

Lets assume we have a project which contains multiple packages A,B,C,D,E,F.

Those packages also need external packages like gtest.

1. I would like to pass this project to the Disroop Multi Package Tool (DMPT)
2. Tell/Configure DMPT with which profiles I want the project to get built
3. define the project version to be built Example ".../1.2.3@disroop/development"
4.1 Then run "dmpt install" for local dev

4.1.1 now dmpt has created a conan workspace so I can use any IDE with a cmake integration.

4.2 Or "dmpt create" for clean ci builds.


DMPT internally does the following:
- creates a dependency tree for each build profile and package with conan info. The vs-code-conan extension should just visualize this file which contains a dot graph.
- find out which required dependencies belong to this project ( in this example A,B,C,D,E,F) and generate the needed conan ws files.
- find out which required dependencies do not belong to this project (in this example gtest).
- find out which of these dependencies must get built for the current profile. 
In dev mode generate a workspace file with editables. Which one will be root?
- In build mode create a list which has a correct build order.

Dev Mode in Detail:
- In dev mode. Generate the workspace. So the developer can work on all packages of the project by using a plain cmake integration with incremental builds.


More Advanced Features:
Select a package and build all project dependencies that:
- depend on this package including transitive deps.
- This package depends on including transitive deps.

Implement DMPT in python.
By using the cli or maybe later using the python API

https://github.com/conan-io/conan/blob/develop/conans/client/conan_api.py

Vs-code-extension: add an integration to dmpt. The vs-code- extension shall just be the glorified dmpt and conan cli runner. (What an IDE actualy is)

