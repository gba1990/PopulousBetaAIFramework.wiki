# Introduction

On "https://github.com/gba1990/PopulousBetaAIFramework/tree/master/levels/exampleFiles" there are some example files of use cases of the framework.

Note, as the project is being carried out, some of these files may end up being outdated for some reason and may not work 100% correctly. Nevertheless I tend to check and update when necessary.

## exampleBuildingPlacingAndConstructing.lua
The [exampleBuildingPlacingAndConstructing_simplified.lua](https://github.com/gba1990/PopulousBetaAIFramework/blob/master/levels/exampleFiles/exampleBuildingPlacingAndConstructing_simplified.lua) is the best start point due to its simplicity. It requires a map with some braves and trees. Set the variables `towerX` and `towerY` to your desired location and the AI (in this case blue) will build a tower there, which, once built will be followed by two huts and later on one more hut.

The braves will automatically be sent to the plans, cutting wood in the process, while trying not to fully cut down trees. Moreover, they will also periodically harvest trees if they are idle.

The file [exampleBuildingPlacingAndConstructing.lua](https://github.com/gba1990/PopulousBetaAIFramework/blob/master/levels/exampleFiles/exampleBuildingPlacingAndConstructing.lua) contains a more "raw" version of the same code, where the modules are being added individualy (instead of using the global function `createAI`), messages are displayed when the huts are placed/built, and one of the modules has been completely replaced by code which subscribes to the OnCreateThing.