# Feature model
A feature model is a compact representation of all the products of the Software Product Line (SPL) in terms of "features". Feature models are visually represented by means of feature diagrams. Feature models are widely used during the whole product line development process and are commonly used as input to produce other assets such as documents, architecture definition, or pieces of code.

A SPL is a family of related programs. When the units of program construction are features—increments in program functionality or development—every program in an SPL is identified by a unique and legal combination of features, and vice versa.

# Feature model elements
## Elements
- **Root feature:** represents the root of the SPL. Commonly, the root feature is named as the SPL name.  
- **Abstract features:** represents features which are not leaf features. These are features that allows to group features in lower levels. 
- **Concrete features:** represents leaf features. 
  - **Selected:** concrete features contains a property called selected, which allows to define if the feature will be selected or not for the current product.
- **Bundle:** is an element that allows to group features with conditions.
  - **BundleType:** represents the bundle type, available options are (i) and, (ii) or, (iii) xor, and (iv) range. These options are explained in the _feature relations_ section.
  - **LowRange:** used when _bundleType_ is _range_. It is used to specific the minimum number of features which can be selected.
  - **HighRange:** used when _bundleType_ is _range_. It is used to specific the maximum number of features which can be selected. Permitted values are numbers or an asterisk (*).

## Constraints
- Only one _root feature_ can be created in each model.

## Cloned elements
- New _concrete_ features are cloned into the [Binding Feature Component model](https://github.com/danielgara/VariaMos/wiki/Models-%E2%80%90-Binding-Feature-Component-model) (if it is available).

# Feature relations

## Relations
Relationships between a parent feature and its child features (or sub-features) are categorized as:
- **Mandatory:** child feature is required.
- **Optional:** child feature is optional.
- **Bundle relations (bundle type):** 
  - **and:** all the sub-features must be selected.
  - **or:** at least one of the sub-features must be selected.
  - **xor:** one of the sub-features must be selected.
  - **range:** the user defines the minimum and maximum sub-features to be selected.

In addition to the parental relationships between features, cross-tree constraints are allowed. The current available cross-tree constraints are:
- **A requires B:** – The selection of A in a product implies the selection of B.
- **A excludes B:** – A and B cannot be part of the same product.

## Constraints
- _Root_ feature cannot have a parent.
- _Bundle_ features can only have as parents _root_ or _abstract_ features.

# Feature model actions

Currently, the feature model only provides two actions.
- **Clear errors:** removes the overlays that marked errors over the features.
- **Check unique feature labels:** verifies that all features contain different labels.

# Feature model example
The next figure shows an example of a feature model.

![ProjectCS](https://i.ibb.co/TgTFVrN/Captura.jpg)