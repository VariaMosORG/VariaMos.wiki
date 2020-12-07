VariaMos uses [vuex](https://vuex.vuejs.org/) to store the application data. You can access to the application data through the _$store_ variable. Following we will present the information stored in the VariaMos application, and its structure.

**Note:** the application data is also stored in the browser LocalStorage.

# Store folder

The _src/store_ folder contains the main files that allows the data to be stored.
- **index.ts:** contains the methods to obtain and modify the information stored by the application.
- **ConfigApp.ts:** contains the structure to manage the data configuration of the application. Such as modelAreaHeight (string), sidebarBackgroundColor (string), displayTopBar (string), installedModels (string[]), and customConfig (string).
- **Project.ts:** contains the structure to manage the data of each project. Such as name (string), xml (string), and availableModels (string[]).

# ConfigApp

# Projects