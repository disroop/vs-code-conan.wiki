Lets assume we have a project which contains multiple packages A,B,C,D,E,F.

Those packages also need external packages like gtest.

1. I would like to pass this project to the plugin/tool
2. Tell it with which profiles I want the project to get built
3. define the project version to be built Example ".../1.2.3@disroop/development"
4. Run "conan autoworspace install" for local dev. ."conan autoworkspace create" for clean ci builds


The plugin/tool then sould:
- create a dependency tree for each build profile
- find out which required dependencies belong to this project ( in this example A,B,C,D,E,F)
- find out which required dependencies do not belong to this project in this example gtest)
- find out which of these dependencies must get build for the current profile. 
In dev mode generate a workspace file with editables. Wich one will be root?
- in build mode create a a list wich has a correct build order.

- in dev mode. Generate the workspace. So the develope can work on all packages of the project by using a plain cmake integration with incremental builds



