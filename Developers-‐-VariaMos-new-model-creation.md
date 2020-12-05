# VariaMos model main classes
There are two classes which are the most important classes that you need to extend, when you have two create a new model in VariaMos (see next figure).

![Model classes](https://i.ibb.co/9NfN7HW/Architecture-Model-overview-2.png)

## Abstract Model Class
It is located in _src/assets/js/model/Model.ts_

### Attributes
A real example of the definition of these attrbiutes can be found in the _src/assets/js/custom_models/feature/FeatureModel.ts_
- **type:** Defines the ID or type of the model. It should be defined using snake_case. For example, _feature_ which represents the FeatureModel.
- **elementClassNames:** Defines a list of the model element class names. For example, the FeatureModel contains four elements _["RootElement", "AbstractElement", "ConcreteElement", "BundleElement"]_
- **elements:** Contains a list of model element objects. For example, the FeatureModel contains in this variable four objects: (i) a RootElement object, (ii) an AbstractElement object, (iii) a ConcreteElement object, and (iv) a BundleElement object.
- **elementClones:** Defines if a model element should be cloned in another model (when it is created). For example, the ConcreteElement (of the FeatureModel) is cloned in the BindingFeatureComponentModel when a new ConcreteElement is created.
- **constraints:** = Array(); //list of constraints between elements
- **modelUtil:** // ModelUtil
- **customElementTexts:** custom element texts to be displayed
- **relationProperties:** //list of relation properties between elements
- **relationStyles:** //list of relation styles between elements

