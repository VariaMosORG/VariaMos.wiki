# FragOP

Fragment-oriented programming (FragOP) is a programming paradigm used to design, implement and reuse domain components in the context of a software product line (SPL). FragOP is based on the definition of six fundamental elements: (i) domain components, (ii) domain files, (iii) fragmentations points, (iv) fragments, (v) customization points, and (vi) customization files. The fragments act as composable units (compositional approach) and the fragmentation points act as annotations (annotative approach). This mix of compositional and annotative approaches allows the FragOP to support multiple assets implemented over different languages, such as PHP, Java, JSP, CSS, HTML, and JavaScript, among others.

VariaMos is designed to provide support to fragment‐oriented programming (through the feature, component, and binding models). However, a backend application is required to assemble the reusable components,, and the derive multiple products.

# Backend installation

In order to support FragOP paradigm, you should run a Spring boot application called "VariaMos Component Management". Information about the installation of this application can be found here: [VariaMosComponentManagement](https://github.com/danielgara/VariaMosComponentManagement).

You can also use the next command `sudo docker run -d -p 8081:8081 --name variamos-cm danielgara/variamoscomponentmanagement`, however, it only contains the component pool for the "ClothingStores SPL example". If you need to customize the component pool files, then this option is not for you.

Once the application is run, you are able to implement a software product line based on FragOP. Next section shows an example of a SPL called ClothingStores. Which a SPL developed with VariaMos and FragOP.

# ClothingStores example

Following we will describe the steps to run a VariaMos FragOP project.

1. Download the ClothingStores VariaMos project JSON file. Download it [here]( https://drive.google.com/file/d/1DQTL6gj-oKsn6XwbLGXuLYDUCjk13_73/view?usp=sharing).
2. Go to VariaMos project, and choose the _import a project_ option. And upload the previously downloaded file.
3. Now, you will find a project called _ClothingStores_

![ProjectCS](https://i.ibb.co/TgTFVrN/Captura.jpg)

4. Go to VariaMos config, and in the _Custom Config_ field, place the next information:

```
{
  "component": {
	"backendURL": "http://localhost:8081/",
	"backendPoolFolder": "uploads/component_pool",
	"backendDerivationFolder": "uploads/component_derived"
  }
}
```

- backendURL should point to the VariaMosComponentManagement application.
- derivation and pool folder are already included by default in the VariaMosComponentManagement application. So you can leave that information as previously presented.

5. Go to the ClothingStores component model, and click Derivation -> Test Component Management Backend. It should display a success message.
6. Go to the ClothingStores component model, and click Derivation -> Execute derivation. It should display a success message.

![Derivation](https://i.ibb.co/pLwtjxN/Captura9.jpg)

7. Go to the ClothingStores component model, and click Derivation -> Obtain product (.zip). You will get a zip file with the derived product code.

# VariaMos/FragOP component model functionalities
The component model already provides the next functionalites.

![Functionalities](https://i.ibb.co/z85krgW/Captura14.jpg)

1. **Test Component Management Backend:** verify that the backend application is running properly.
2. **Show File Code:** if the user clicks a cell that represents a fragment, file or custom file, then, this option allows to see the content of those files.
3. **Execute Derivation:** executes a product derivation based on the selected concrete features (in the FeatureModel).
4. **Customize Derivation:** allows to customize a derivation.
5. **Verify Derivation:** allows to verify a derivation (code syntax).
6. **Obtain product (.zip):** generates a zip file that contains the derived and customized product code.
