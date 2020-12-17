# Feature model
A feature model is a compact representation of all the products of the Software Product Line (SPL) in terms of "features". Feature models are visually represented by means of feature diagrams. Feature models are widely used during the whole product line development process and are commonly used as input to produce other assets such as documents, architecture definition, or pieces of code

A SPL is a family of related programs. When the units of program construction are features—increments in program functionality or development—every program in an SPL is identified by a unique and legal combination of features, and vice versa.

# Feature model elements

- **Root feature:** represents the root of the SPL. Commonly the root feature is named as the SPL name.  
- **Abstract features:** represents features which are not leaf features. These are features that allows to group features in lower levels. 
- **Concrete features:** represents leaf features. These features contains a property called selected, which allows to define if the feature will be selected for the current product or not.
- **Bundle:** is an element that allows to group features with conditions.
  - *and:* 
  - *or:* 
  - *xor:* 
  - *range:* 

# Feature relations

# Feature model actions