# Microsoft's technique for architecture and design

In order to design the VariaMos architecture, we followed the [Microsoft's technique for architecture and design](https://subscription.packtpub.com/book/application_development/9781788624060/5/ch05lvl1sec45/microsoft-s-technique-for-architecture-and-design). This technique involves the development of five stages with are presented in the next figure, and discussed following.

![architecture](https://i.ibb.co/K672PjP/captura18.png)

### 1. Architecture objectives
We defined the next main objetives which were used as a base to develop the new architecture. 
* **1.1** Support product maintainability.
* **1.2** Support product evolution.
* **1.3** Support new models creation (also considering usability).
* **1.4** Support a multi-developer environment.
* **1.5** Support external applications.
* **1.6** Support the extension of the model capabilities.
* **1.7** Support data storage.

### 2. Key scenarios
We defined the next main four scenarios that the new architecture should support.
* **2.1** Final users should be able to draw new models easily.
* **2.2** Models should communicate easily with external applications.
* **2.3** Developers should be able to install available models or plugins as desired.
* **2.4** New models or extensions should not affect the project maintainability and evolution.