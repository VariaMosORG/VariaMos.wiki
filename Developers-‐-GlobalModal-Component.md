This documentation is under development.

## Attributes
Next, we will present the GlobalModal attributes.

- **title:** references the global modal header title.
- **mainAction:** specifies an action (function) that will be executed if the modal confirm button is clicked.
- **secondaryAction:** specifies an action (function) that will be executed if the modal close button is clicked.
- **secondaryMessage:** specifies if the modal should disappear (false) or not (true) once the confirm action is finished.
- **spinnerActive:** specifies if the modal spinner should be displayed while the main or secondary actions are running.

## Methods
Next, we will present the main GlobalModal methods.
* **setData:** initialize the modal. Following, we will explain the received parameters.
  * **type:** 

## Useful examples

* **Modal with a body message and only a close button:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/views/Projects.vue) -> check _createProject()_ method.
* **Modal with custom HTML body and only a close button:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _xml()_ method.
* **Modal with a confirm button and a confirm action:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/views/Projects.vue) -> check _removeProject()_ method.
* **Modal with a confirm button, a confirm action, and a close action:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/views/Projects.vue) -> check _importAllProjectCheck()_ method.
* **Modal with an upload file option and only a close button:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/assets/js/variamosgraph/ConfigButtonActions.ts) -> check _import()_ method.
* **Modal with a confirm button, a confirm action that does not disappear, and the modal is changed when an Axios action is finished:** can be found [here](https://github.com/danielgara/VariaMos/blob/main/src/assets/js/custom_models/component/custom/ComponentDerivation.vue) -> check _executeDerivation()_ method.