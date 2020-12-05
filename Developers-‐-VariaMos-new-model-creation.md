# VariaMos model main classes
There are two classes which are the most important classes that you need to extend, when you have two create a new model in VariaMos (see next figure).

![Model classes](https://i.ibb.co/L9b6c5j/Architecture-Model-overview-1.png)

## Abstract Model Class
It is located in _src/assets/js/model/Model.ts_

### Attributes
- **type:** Defines the ID or type of the model. It should be defined using snake_case. For example: _feature_ which represents the FeatureModel.
- **elementClassNames**
- **elements** = Array(); // ModelElement[]
- **actions** // ModelActions
- **elementClones** // element clones
- **constraints** = Array(); //list of constraints between elements
- **modelUtil** // ModelUtil
- **customElementTexts** custom element texts to be displayed
- **relationProperties** //list of relation properties between elements
- **relationStyles** //list of relation styles between elements

