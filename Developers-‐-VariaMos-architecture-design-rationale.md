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