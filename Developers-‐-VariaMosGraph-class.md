# VariaMosGraph

VariaMosGraph is the one of the most important classes under the VariaMos framework. This class is responsible for managing the models lifecycle. 
It is located in _src/assets/js/variamosgraph/VariaMosGraph.ts_. 

## Attributes
Next, we will present the VariaMosGraph attributes. Many of these attributes represent mxGraph classes. This is due to VariaMos uses mxGraph library as a base to represent the VariaMos models.

- **graph (mxGraph object):** represents the mxGraph object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxGraph-js.html#mxGraph)
- **model (mxGraphModel object):** represents the mxGraphModel object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/model/mxGraphModel-js.html)
- **keyHandler (mxKeyHandler object):** represents the mxKeyHandler object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/handler/mxKeyHandler-js.html#mxKeyHandler)
- **modelType (string):** represents the model ID or type - for example _feature_
- **className (string):** represents the model type but presented in a beautiful way - for example _FeatureModel_
- **currentProject (Project object):** represents the current project which is stored in the browser memory. More info [here](https://github.com/danielgara/VariaMos/wiki/Developers-%E2%80%90-VariaMos-data-storage)
- **divContainer (HTMLElement):** represents the div that displays the model graph.
- **divNavigator (HTMLElement):** represents the div that displays the model navigation area.
- **divElements (HTMLElement):** represents the div that displays the model elements area.
- **divProperties (HTMLElement):** represents the div that displays the element properties area.
- **configButtonActions (ConfigButtonActions object):** represents the configButtonActions object, which can be based on the default ConfigButtonActions class, or based on a custom class defined inside the _model/config_ folder. For example, the FeatureModel contains a _src/assets/js/variamosgraph/ConfigButtonActions.ts_ file which is loaded instead of the default _src/assets/js/custom_models/feature/config/ConfigButtonActions.ts_ file.
- **configElements (configElements object):** represents the configElements object, which can be based on the default ConfigElements class, or based on a custom class defined inside the _model/config_ folder.
- **configProperties (configProperties object):** represents the configProperties object, which can be based on the default ConfigProperties class, or based on a custom class defined inside the _model/config_ folder.
- **configKeys (configKeys object):** represents the configKeys object, which can be based on the default ConfigKeys class, or based on a custom class defined inside the _model/config_ folder.
- **configRelations (configRelations object):** represents the configRelations object, which can be based on the default ConfigRelations class, or based on a custom class defined inside the _model/config_ folder.
- **layers (string[]):** represents the available layers/models for the current project. For example, _["feature", "component"]_
- **$store:** represents the vuex application state. More info [here](https://vuex.vuejs.org/guide/)
- **$modal:** represents the GlobalModal vue component. More info [here](https://github.com/danielgara/VariaMos/wiki/Developers-%E2%80%90-GlobalModal-Component)
- **modelUtil (ModelUtil object):** represents the ModelUtil object. A class which contains useful functionalities for model navigation and searches.
- **configApp (configApp object):** //references the current configApp object. More info [here](https://github.com/danielgara/VariaMos/wiki/Developers-%E2%80%90-VariaMos-data-storage)
- **customData (JSON); //references customData to maintain while navigating between models.

## Methods

# VariaMosGraph linked classes overview

Following we present a diagram that connects VariaMosGraph with other useful classes.

![VGraph](https://i.ibb.co/zr4g1YJ/Architecture-VGraph-overview.png)

# VariaMosGraph config classes overview

![VGraphGraphical](https://i.ibb.co/R4cxYSs/Architecture-VGraph-overview-graphical.png)

## ConfigButtonActions

##  ConfigRelations

##  ConfigElements

##  ConfigKeys

##  ConfigProperties
