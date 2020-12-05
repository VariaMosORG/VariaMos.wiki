# VariaMos model main classes
There are two classes which are the most important classes, that you need to extend when you have two create a new model (see next figure).

![Model classes](https://i.ibb.co/L9b6c5j/Architecture-Model-overview-1.png)

## Abstract Model Class
It is located in _src/assets/js/model/Model.ts_

### Attributes
- type:string; //for example feature
- elementClassNames:string[];
- elements:any = Array(); // ModelElement[]
- actions:any; // ModelActions
- elementClones:any = {}; // element clones
- constraints?:any = Array(); //list of constraints between elements
- modelUtil?:any; // ModelUtil
- customElementTexts?:any; // custom element texts to be displayed
- relationProperties:any = Array(); //list of relation properties between elements
- relationStyles:any = Array(); //list of relation styles between elements

