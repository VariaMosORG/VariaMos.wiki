# VariaMos model main classes
There are two classes which are the most important classes that you need to extend, when you have two create a new model in VariaMos (see next figure).

![Model classes](https://i.ibb.co/9NfN7HW/Architecture-Model-overview-2.png)

## VariaMos use of MxGraph
VariaMos modeling is based on MxGraph, we recommend you to take a look of the [MxGraph Tutorial](https://jgraph.github.io/mxgraph/docs/tutorial.html). Because most of the VariaMos modeling features are based on the MxGraph elements. 
For example, VariaMos model elements represent _vertices_ (vertex) in the MxGraph vocabulary, and VariaMos model element relations represent _edges_ in the MxGraph vocabulary.

## Abstract Model Class
It is located in _src/assets/js/model/Model.ts_

### Attributes
A real example of the definition of these attributes can be found in the _src/assets/js/custom_models/feature/FeatureModel.ts_ file
- **type:** Defines the ID or type of the model. It should be defined using snake_case. For example, _feature_ which represents the FeatureModel.
- **elementClassNames:** Defines a list of the model element class names. For example, the FeatureModel contains four elements _["RootElement", "AbstractElement", "ConcreteElement", "BundleElement"]_
- **elements:** Contains a list of model element objects. For example, the FeatureModel contains in this variable four objects: (i) a RootElement object, (ii) an AbstractElement object, (iii) a ConcreteElement object, and (iv) a BundleElement object.
- **elementClones:** Defines if a model element should be cloned in another model (when it is created). For example, the ConcreteElement (of the FeatureModel) is cloned in the BindingFeatureComponentModel when a new ConcreteElement is created.
- **constraints:** Defines a set of relation rules between the model elements. For example, in the FeatureModel, the BundleElement can be only linked (related) with one AbstractElement or RootElement.
- **modelUtil:** Represents the ModelUtil class which contains a set of useful funcitonalities.
- **customElementTexts:** By default all model elements contain and display (in the modeling area) the value of a property called "label". This behavior can be changed in this attribute. For example, in the FeatureModel, the BundleElement displays by default the value contained in another property called "BundleType".
- **relationProperties:** By default all relations between model elements contain a property called "label". However, with this attribute you can extend those properties for your model element relations. For example, the FeatureModel extends the quantity of relation properties, and includes a new property called _relType_ for some of the model element relations.
- **relationStyles:** By default all relations between model elements are represented as black arrows. However, you can extend this behavior. For example, the ComponentModel defines some red arrows for some specific relations.

### Methods
A real example of the definition of these methods can be found in the _src/assets/js/custom_models/feature/FeatureModel.ts_ file. Besides the getters and setters, we have the next useful methods.
- **overlayStart:** Allows to define custom overlays over the model elements. For example, the FeatureModel defines a green icon over the ConcreteElements which have the Selected property as true.
- **customConstraintsRelations:** Allows to define other complex relation restrictions that cannot be applied with the _constraints_ attribute. For example, the ComponentModel defines a restriction that one FragmentElement can only be linked (related) to one ComponentElement.
- **customConstraintsElementCreation:** Allows to define restrictions when a new element is created. For example, the FeatureModel defines a restriction that only one RootFeature can exist in a specific model. 
- **customGraphConfig:** Allows to define or override the Graph configuration.

## Abstract ModelElement Class
It is located in _src/assets/js/model/ModelElement.ts_

### Attributes
A real example of the definition of these attributes can be found in the _src/assets/js/custom_models/feature/elements/ConcreteElement.ts_ file
- **icon:** Represents the figure of the element. For example, it is _rectangle.png_ for the ConcreteElement
- **type:** Represents the ID or type of the element. For example, it is _concrete_ for the ConcreteElement
- **width:** Represents the width of the element. For example, it is _100_ for the ConcreteElement
- **height:** Represents the height of the element. For example, it is _35_ for the ConcreteElement
- **style:** Represents the style of the element (more info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/view/mxStylesheet-js.html)). For example, it is _shape=ellipse_ for the BundleElement
- **label:** Represents the label or text of the element. For example, it is _Concrete Feature_ for the ConcreteElement
- **properties:** Contain a set of properties that should be added to the current element. For example, all ConcreteElements will contain a _Selected _ property (which is a checkbox, and its default value is false).
- **currentModel:** Represents the Model which is connected to the current ModelElement. For example, it is _FeatureModel_ for the ConcreteElement

### Methods
A real example of the definition of these methods can be found in the _src/assets/js/custom_models/feature/elements/ConcreteElement.ts_ file. The ModelElement abstract class only contains getters and setters. However, as show in the ConcreteElement file, you can extend and create new methods when needed.

# VariaMos create a new model

## Model creation example
Following we will present the steps to create a new model in VariaMos. In this case we will create a new model called _circle_.

1. Create a folder called _circle_ here _src/assets/js/custom_models/circle_
2. Create a file called _CircleModel.ts_ here _src/assets/js/custom_models/circle/CircleModel.ts_. Then, put the next content inside that file:

```javascript
import { Model } from "../../model/Model";

export class CircleModel extends Model {

    public constructor() {
        super(
            "circle",
            ["CircleElement"]
        );
    }
}
```

3. Create a folder called _elements_ here _src/assets/js/custom_models/circle/elements_
4. Create a file called _CircleElement.ts_ here _src/assets/js/custom_models/circle/elements/CircleElement.ts_. Then, put the next content inside that file:

```javascript
import { ModelElement } from "../../../model/ModelElement";

export class CircleElement extends ModelElement {
    public constructor(currentModel:any){
        super(
            "circle.png",
            "Circle",
            100,
            100,
            "shape=ellipse",
            "Circle",
            currentModel
        );
    }
}
```

5. Create a folder called _img_ here _src/assets/js/custom_models/circle/img_
6. Copy the _src/assets/js/custom_models/feature/img/bundle.png_ file in this path _src/assets/js/custom_models/circle/img/circle.png_ (rename it).
7. Run VariaMos, open VariaMos in the browser, and go to the config section. Click the button "Discover installed models". Now the circle model should appear in the list.
8. Go to the projects section, and create a new project only selecting the circle Model.
9. Open that project and select the CircleModel. Congratulations you have created a new model in VariaMos.

**Note:** this model even represents a plugin model which is available in the VariaMos code (in _plugins/circle_).

![NewModel](https://i.ibb.co/253rZQf/Captura3.jpg)

## Model creation structure
Following we will present an example of how VariaMos models can be extended and created.

![ComponentFolder](https://i.ibb.co/s60ytPN/Captura4.jpg)

- **config:** it is a folder in which you can redefine the VariaMosGraph main components (such as buttons, keys, among others). More info about VariaMosGraph [here](https://github.com/danielgara/VariaMos/wiki/Developers-%E2%80%90-VariaMosGraph-class). For example, the FeatureModel contains a ConfigButtonActions.ts file which shows how to override the default ZoomIn button functionality (remove block of comments if you want to see it in action).
- **custom:** here you define all your files that should not be placed in the other model folder options. For example, the ComponentModel define some files with custom functionalities and custom vue files to execute "product derivations".
- **elements:** here you define all your model element classes.
- **img:** here you place all your model element images.
- **xml:** here you place your custom xml element shapes. For example, the ComponentModel defines some custom shapes for the FragmentElement and ComponentElement. More info [here](https://jgraph.github.io/mxgraph/docs/js-api/files/shape/mxShape-js.html).
- **MyModelModel.ts:** represent the main model class. Here you define your class attributes and methods.
- **MyModelModelActions.vue:** it is a custom class that can be create to define complex functionalities that cannot be defined in the previous folders and files. This file is loaded automatically and the developer can implement its complex features here. For example, the FeatureModel contains a FeatureModelActions.vue file which includes some Model Actions (and buttons) to the model diagram.

## Model elements represented graphically
The next figure shows how the model elements are linked to the VariaMos model view

![ModelGraphical](https://i.ibb.co/5MFVjPM/Architecture-Model-overview-graphical.png)

## Model as a plugin for the VariaMos community
- If you consider that the model you designed could be useful for the VariaMos community, please read the [plugin creation documentation](https://github.com/danielgara/VariaMos/wiki/Developers-%E2%80%90-VariaMos-plugin-creation)
