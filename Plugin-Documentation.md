# Plugins

A plugin is a software add-on that is installed on a program, enhancing its capabilities. VariaMos support two ways of enhancement (i) internal or (ii) external.

## External plugins
External plugins are non intrusive software addons. They are external projects with their own life cycle, own repository, and own developers team.
 
Commonly, these plugins represent applications developed under a micro-service or SOA architecture. They establish a communication through REST, sharing JavaScript Objects (JSON). 

These plugins are developed with the intention of extending the VariaMos front-end capabilities. 

### Example

The [fragment‐oriented programming (FragOP) - External plugin](https://github.com/danielgara/VariaMos/wiki/External-Plugins-%E2%80%90-Fragment%E2%80%90oriented-programming-(FragOP)) enhanced the VariaMos Component Model, with new capabilities for component assembling, product derivation, and many more.

### External plugin creation

There is not a guide to develop external plugins, since they can be developed in any software language, by any team, and with any software architecture. However, we recommend to develop these plugins as REST micro-services or REST SOA applications. The communication with the front-end is achieved thorugh the [Axios JavaScript library](https://github.com/axios/axios), which is already installed in VariaMos.

## Internal plugins

# Additional documentation

Following we will present the available documentation.

- [Users ‐ VariaMos installation](https://github.com/danielgara/VariaMos/wiki/Users-%E2%80%90-VariaMos-installation)