# VariaMosGraph

VariaMosGraph is the one of the most important classes under the VariaMos framework. This class is responsible for managing the models lifecycle. 
It is located in _src/assets/js/variamosgraph/VariaMosGraph.ts_. 

## Attributes
Next, we will present the VariaMosGraph attributes. Many of these attributes represent mxGraph classes. This is due to VariaMos uses mxGraph library as a base to represent the VariaMos models.

- **graph (mxGraph object):** represents the mxGraph object. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxGraph-js.html#mxGraph)
model:any; //mxGraphModel (mxGraphModel)
keyHandler:any; //mxKeyHandler (mxKeyHandler)
modelType:string = ""; //current model type - example feature
className:string = ""; //current className - example FeatureModel
currentModel:any; //current loaded model (example FeatureModel)
currentProject:any; //current project (ProjectClass)
divContainer:any; //div container (HTMLElement)
divNavigator:any; //div navigator (HTMLElement)
divElements:any; //div elements (HTMLElement)
divProperties:any; //div properties (HTMLElement)
configButtonActions:any; //configButtons (ConfigButtonActions)
configElements:any; //configElements (ConfigElements)
configProperties:any; //configProperties (ConfigProperties)
configKeys:any; //configKeys (ConfigKeys)
configRelations:any; //configRelations (ConfigRelations)
layers:any; //availble layers of the current model
$store:any; //references vuex store
$modal:any; //references modalPlugin
modelUtil:any; // ModelUtil
configApp:any; //references current configApp (ConfigApp)
customData:any = {}; //references customData to maintain while navigating between models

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
