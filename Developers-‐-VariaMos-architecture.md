# VariaMos current architecture
The following image represents the VariaMos current architecture.

![VariaMos structure](https://i.ibb.co/q1JmDcr/Architecture-Varia-Mos-structure-2.png)

## VariaMos - development server
It represents the VariaMos development environment. VariaMos is based on the next technologies.
- **mxGraph:** mxGraph is a JavaScript diagramming library that enables interactive graph and charting applications to be quickly created that run natively in any major browser that is supported by its vendor. **In fact, it is based on _ts-mxgraph_**. A Tiny Typescript Wrapper for mxGraph. More info [here](https://www.npmjs.com/package/ts-mxgraph)
- **Vue.js:** Vue.js is a Progressive JavaScript Framework. Currently, VariaMos is based on Vue.js 3.0.0.
- **TypeScript:** TypeScript is an open-source language which builds on JavaScript, one of the world's most used tools, by adding static type definitions. Currently, VariaMos is based on TypeScript 3.9.3.
- **Docker:** VariaMos contains a Dockerfile which allows an easy deployment.

### Other main characteristics

- **store:** VariaMos uses Vuex to manage the application data. Vuex is a state management pattern + library for Vue.js applications. It serves as a centralized store for all the components in an application, with rules ensuring that the state can only be mutated in a predictable fashion. More info [here](https://vuex.vuejs.org/).
- **Vue Class Component:** VariaMos uses vue-class-component to create the Vue files as TypeScript classes. More info [here](https://github.com/vuejs/vue-class-component/issues/406).

## VariaMos - deployment server

The deployment server represents the location in which a VariaMos application is deployed. Commonly, you need to build the Vue application and store the distribution folder inside your deployment server.

## Client

It represents the application users. VariaMos can be used in different browsers, just accessing the deployed application URL.

## External useful applications

VariaMos can be extended with micro-services applications (or SOA applications). We called those applications as [external plugins](https://github.com/danielgara/VariaMos/wiki/Plugin-Documentation). 

Commonly, those applications group specific functionalities that can be useful for specific VariaMos models. Communication can be done through JSON data, and the URL path can be placed in the _customConfig_ information. 

For example, the ComponentModel can be extended with the use of a microservice application called _VariaMosComponentManagement_ which can be used to store files, and assemble components. A real example about connecting VariaMos with an external application can be found [here](https://github.com/danielgara/VariaMos/wiki/Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)).

# VariaMos architecture history
The VariaMos project has evolved over several architecture iterations and designs. The last two main architecture designs are presented next.
- **[Java Desktop Application](https://github.com/SPLA/VARIAMOS) (2014 to 2018):** it was designed as a monolith architecture with a complex meta-modeling functionality. 
  - It was very difficult to maintain and evolve.
  - It used a library called mxGraph (Java version) to support the model creation.
  - The meta-modeling was a complex feature which was not very usable, and it made difficult to create new models.
  - There was a mix of view code, controller code, and model code inside the Java files. So, it did not contain a proper layer separation.
- **Web Application (2018-2019):** it was splitted into two projects: (i) a Vue [front-end application](https://github.com/SPLA/VARIAMOS-WEB), and (ii) a spring boot [back-end application](https://github.com/SPLA/VARIAMOS-SERVICES).
  - The front-end application was designed with Vue 2.0.
  - The front-end application used a library called mxGraph (JavaScript version) to support the model creation.
  - The front-end application contained a proper layer separation, which improved the maintainability and evolution.
  - The front-end application improved the model creation usability.
  - After a while, the front-end application contained a lot of functionalities which were developed by several researchers and students. At the end, this was a critical factor which spread errors, and dismissed the project maintainability and evolution.
  - The back-end application was designed with spring boot.
  - The back-end application was designed under a service-oriented architecture.
  - After a while, the back-end application contained a lot of functionalities which were developed by several researchers and students. At the end, this was a critical factor which spread errors, and dismissed the project maintainability and evolution.

Based on the previous experience, we designed a new project and a new VariaMos architecture. The new architecture was designed based on specific design rationales which dismisses many of the previous VariaMos project problems. These design rationales are presented in the next section.

# VariaMos architecture design rationales
The new architecture design is considered as a [brownfield development](https://en.wikipedia.org/wiki/Brownfield_(software_development)). We took all the lessons learned during the last years and all the legacy code, to improve the design of the new architecture. Following, we will present the main design rationales which molded the current VariaMos architecture.

### R1: VariaMos as a Framework

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R2: Use of Vue 3.0

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R3: Use of TypeScript

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R4: Use of ts-mxgraph

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R5: Use of Internal Plugins

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R6: Use of External Plugins

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R7: Use of Axios

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R8: Use of Vue-Class-Component

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla

### R9: Use of Docker

Item | Description
--- | --- 
Justification | bla bla 
Past version example |  bla bla
Current version example | bla bla