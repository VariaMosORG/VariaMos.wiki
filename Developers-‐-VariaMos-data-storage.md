VariaMos uses [vuex](https://vuex.vuejs.org/) to store the application data. You can access to the application data through the _$store_ variable. Following we will present the information stored in the VariaMos application, and its structure.

**Note:** the application data is also stored in the browser LocalStorage.

![Browser](https://i.ibb.co/GvDHbWz/Captura12.jpg)

# Store folder

The _src/store_ folder contains the main files that allows the data to be stored.
- **index.ts:** contains the methods to obtain and modify the information stored by the application.
- **ConfigApp.ts:** contains the structure to manage the data configuration of the application. Such as modelAreaHeight (string), sidebarBackgroundColor (string), displayTopBar (string), installedModels (string[]), and customConfig (string).
- **Project.ts:** contains the structure to manage the data of each project. Such as name (string), xml (string), and availableModels (string[]).

# ConfigApp

It is finally stored in the _variamosConfigApp_ key in LocalStorage. Represents a ConfigApp object in JSON format.

The most important element of ConfigApp is customConfig. **customConfig** serves as a location to store the models custom data (as a JSON). The structure is presented next.

```
{
  "component": {
	"backendURL": "http://localhost:8081/",
	"backendPoolFolder": "uploads/component_pool",
	"backendDerivationFolder": "uploads/component_derived"
  },
  "myModel": { ... }
}
```

# Projects

It is finally stored in the _variamosProjects_ key in LocalStorage. Represents an array of Project objects in JSON format.