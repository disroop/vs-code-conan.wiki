Lets assume we have a project with contains multiple packages A,B,C,D,E,F

Those packages also need external packages like gtest, 

1. I would like to pass this project to the plugins
2. Tell with wich profiles I want the project to get built
3. define the project version to be built example ".../1.2.3@disroop/development"


The plugin then sould:
- create a dependency tree for each profile
- find out wich required dependencies belong to this project ( in this example A,B,C,D,E,F)
- find out wich required dependencies do not belong to this project in this example A,B,C,D,E,F)
- find out which of these 



