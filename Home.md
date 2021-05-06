# UI5 Training Wiki
_Supporting documentation for all the walkthrough steps and any additional learning._

# Documentation: Walkthrough Steps

- [UI5 Training Wiki](#ui5-training-wiki)
- [Documentation: Walkthrough Steps](#documentation-walkthrough-steps)
  - [Step 1: Hello World](#step-1-hello-world)
  - [Step 2: Bootstrap](#step-2-bootstrap)
  - [Step 3: Controls](#step-3-controls)
  - [Step 4: XML Views](#step-4-xml-views)
  - [Step 5: Controllers](#step-5-controllers)
  - [Step 6: Modules](#step-6-modules)
  - [Step 7: JSON Model](#step-7-json-model)
  - [Step 8: Translatable Texts](#step-8-translatable-texts)
  - [Step 9: Component Configuration](#step-9-component-configuration)
    - [Questions:](#questions)
  - [Step 10: Descriptor for Applications](#step-10-descriptor-for-applications)
  - [Step 11: Pages and Panels](#step-11-pages-and-panels)
  - [Step 12: Shell Control as Container](#step-12-shell-control-as-container)
  - [Step 13: Margins and Paddings](#step-13-margins-and-paddings)
  - [Step 14: Custom CSS and Theme Colors](#step-14-custom-css-and-theme-colors)
  - [Step 15: Nested Views](#step-15-nested-views)

## Step 1: Hello World

Created a simple one page html file inside the webapp folder as an initial structure setup (webapp/...) and root file specification:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>SAPUI5 Walkthrough</title>
</head>
<body>
	<div>Hello World</div>
</body>
</html>
```

## Step 2: Bootstrap

Loaded the SAPUI5 framework from the webserver. 

The below illustrates what each property specifies:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>SAPUI5 Walkthrough</title>
	<!--
	src = reference to the webserver SAPUI5 framework
	data-sap-ui-theme= SAPUI5 controls support themes, in thise case sap_belize
	data-sap-ui-libs= this specifies the UI library
	data-sap-ui-compatVersion= this defines the compatibility version as edge 
	data-sap-ui-async= setting the process of "bootstrapping" to run asynchronously
	data-sap-ui-onInit= this defines the module to be loaded initially in a declarative way by defining the module to be loaded initially
	data-sap-ui-resourceroots= this tells SAPUI5 core that resources in the sap.ui.demo.walkthrough namespace are located in the same folder as 
                                   index.html
	-->
	<script
		id="sap-ui-bootstrap"
		src="https://openui5.hana.ondemand.com/resources/sap-ui-core.js"
		data-sap-ui-theme="sap_belize"
		data-sap-ui-libs="sap.m"
		data-sap-ui-compatVersion="edge"
		data-sap-ui-async="true"
		data-sap-ui-onInit="module:sap/ui/demo/walkthrough/index"
		data-sap-ui-resourceroots='{
			"sap.ui.demo.walkthrough": "./"
		}'>

	</script>
</head>
<body>
<div>Hello World</div>

</body>
</html>
```

## Step 3: Controls

In this step "Hello World" is displayed by a SAPUI5 control.

The first JavaScript file is introduced to the structure and code is below:

```javascript
sap.ui.define([
	"sap/m/Text"

], function (Text) {
	"use strict";

	new Text({
		text: "Hello World"
	}).placeAt("content");

});
```

Instead of fixed text value in HTML it is now:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>SAPUI5 Walkthrough</title>
	<script
		id="sap-ui-bootstrap"
		src="https://openui5.hana.ondemand.com/resources/sap-ui-core.js"
		data-sap-ui-theme="sap_belize"
		data-sap-ui-libs="sap.m"
		data-sap-ui-compatVersion="edge"
		data-sap-ui-async="true"
		data-sap-ui-onInit="module:sap/ui/demo/walkthrough/index"
		data-sap-ui-resourceroots='{
			"sap.ui.demo.walkthrough": "./"
		}'>
	</script>
</head>
<body class="sapUiBody" id="content">
<!-- 
The main difference instead of below it is the above code
<div>Hello World!</div>
-->
</body>

</html>
```

## Step 4: XML Views

In this step the view in MVC is introduced. SAPUI5 supports multiple view types (XML, HTML, JS) - in this example XML is used as it is the most readable code and will force us to separate the view declaration from the controller logic, yet the look of the UI will not change.

A new folder is added to the root webapp/view... and within it a new file view/App.view.xml

```xml
<mvc:View
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
</mvc:View>
```

The above references the default namespace "sap.m" where the majority of the UI assets are located (https://sapui5.hana.ondemand.com/#/api/sap.m); it also references "sap.ui.core.mvc" (https://sapui5.hana.ondemand.com/#/api/sap.ui.core.mvc) this is where SAPUI5 views and all other MVC assets are located.

Now that the relevant references are added, text control is declared.

```xml
<mvc:View
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
   <Text text="Hello World"/>
</mvc:View>
```

In the webapp/index.js below:

```javascript
sap.ui.define([
	"sap/ui/core/mvc/XMLView"
], function (XMLView) {
	"use strict";

	XMLView.create({
		viewName: "sap.ui.demo.walkthrough.view.App"
	}).then(function (oView) {
		oView.placeAt("content");
	});

});
```
Above utilizes App XML view instead of the sap.m.text - sap.ui.demo.walkthrough.view prefix is used to uniquely identify the resource online. 

## Step 5: Controllers

Next, Controller in MVC is introduced. Firstly, the controller reference is added to the View and the text element is replaced with a button and is given an action:

```xml
<mvc:View
   controllerName="sap.ui.demo.walkthrough.controller.App"
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
   <Button
      text="Say Hello"
      press=".onShowHello"/>
</mvc:View>
```

We then add the new folder webapp/controller... and within it the controller file controller/app.controller.js

```javascript
sap.ui.define([
   //below is the reference to the api for controller
   "sap/ui/core/mvc/Controller"
], function (Controller) {
   "use strict";
   return Controller.extend("sap.ui.demo.walkthrough.controller.App", {
      onShowHello : function () {
         // show a native JavaScript alert
         alert("Hello World");
      }
   });
});
```

The changes above has added a button the HTML file which when clicked will trigger a popup box saying hello!

## Step 6: Modules

In SAPUI5 resource is often referred to as modules. In this step the alert from the previous exercise is replaced with a Message Toast from the sap.m library.

The controller/app.controller.js file is modified:

```javascript
sap.ui.define([
   "sap/ui/core/mvc/Controller",
   "sap/m/MessageToast" // this "module" is added 
], function (Controller, MessageToast) {
   "use strict";
   return Controller.extend("sap.ui.demo.walkthrough.controller.App", {
      onShowHello : function () {
         MessageToast.show("Hello World"); // and this is the module being utilized
      }
   });
});
```

## Step 7: JSON Model

In the webapp/controller/app.controller.js

```javascript
sap.ui.define([
   "sap/ui/core/mvc/Controller",
   "sap/m/MessageToast",
   "sap/ui/model/json/JSONModel" // reference to the JSON model is added
   // it is also added to the parameter field of this function
], function (Controller, MessageToast, JSONModel) {
   "use strict";
   return Controller.extend("sap.ui.demo.walkthrough.controller.App", {
      onInit : function () {
         // set data model on view
         var oData = {
            recipient : {
               name : "World"
            }
         };
         var oModel = new JSONModel(oData);
         this.getView().setModel(oModel);
      },
      onShowHello : function () {
         MessageToast.show("Hello World");
      }
   });
});
```
Next the input is added (sap.m.Input) to the view:

```xml
<mvc:View
   controllerName="sap.ui.demo.walkthrough.controller.App"
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
   <Button
      text="Say Hello"
      press=".onShowHello"/>
   <!--
       below is the input element the {...} indicate that data is taken from the value of the
       recipient's object name property, this is called "data binding" /recipient/name declares the path in the model
   -->
   <Input
      value="{/recipient/name}"
      description="Hello {/recipient/name}"
      valueLiveUpdate="true"
      width="60%"/>
</mvc:View>
```
## Step 8: Translatable Texts

In this step the text values used are moved to a separate resource file. This not only means that all the values are in one place but so that they can also be translated to other languages if needed. This process is called internalization.

A new folder is added webapp/i18n... within that a new file i18n/i18n.properties.

```properties
showHelloButtonText=Say Hello
helloMsg=Hello {0}
```

The properties file for texts contains name-value pairs for each element. You can add any number of parameters to the texts by adding numbers in curly brackets to them. These numbers correspond to the sequence in which the parameters are accessed (starting with 0).

controller/App.controller.js

```js
sap.ui.define([
   "sap/ui/core/mvc/Controller",
   "sap/m/MessageToast",
   "sap/ui/model/json/JSONModel",
   "sap/ui/model/resource/ResourceModel" // this is the new reference
   // below resource model is added to the parameter list
], function (Controller, MessageToast, JSONModel, ResourceModel) {
   "use strict";
   return Controller.extend("sap.ui.demo.walkthrough.controller.App", {
     onInit : function () {
         // set data model on view
         var oData = {
            recipient : {
               name : "World"
            }
         };
         var oModel = new JSONModel(oData);
         this.getView().setModel(oModel);
         // set i18n model on view
         var i18nModel = new ResourceModel({
            bundleName: "sap.ui.demo.walkthrough.i18n.i18n"
         });
         this.getView().setModel(i18nModel, "i18n");
      },
      onShowHello : function () {
         // read msg from i18n model
         var oBundle = this.getView().getModel("i18n").getResourceBundle();
         var sRecipient = this.getView().getModel().getProperty("/recipient/name");
         var sMsg = oBundle.getText("helloMsg", [sRecipient]);
         // show message
         MessageToast.show(sMsg);
      }
   });
});
```
In the onInit function we instantiate the ResourceModel that points to the new message bundle file where our texts are now located (i18n.properties file).

webapp/view/App.view.xml

```xml
<mvc:View
   controllerName="sap.ui.demo.walkthrough.controller.App"
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
   <!-- Below illustrates using the i18n resourece file for text -->
   <Button
      text="{i18n>showHelloButtonText}"
      press=".onShowHello"/>
   <Input
      value="{/recipient/name}"
      description="Hello {/recipient/name}"
      valueLiveUpdate="true"
      width="60%"/>
</mvc:View>
```
In the XML view, we use data binding to connect the button text to the showHelloButtonText property in the i18n model. A resource bundle is a flat structure, therefore the preceding slash (/) can be omitted for the path.

## Step 9: Component Configuration

After all three parts of the MVC has been introduced another important structural aspect of SAPUI5 is set.

This step encapsulated all the UI assets in a component that is independent from the index.html file. Components are independent and reusable parts used in SAPUI5 applications. Whenever we access resources, we will now do this relatively to the component (instead of relatively to the index.html). This architectural change allows our app to be used in more flexible environments than our static index.html page, such as in a surrounding container like the SAP Fiori launchpad.

The component file is added in webapp/Component.js

```js
sap.ui.define([
   "sap/ui/core/UIComponent"
], function (UIComponent) {
   "use strict";
   return UIComponent.extend("", {

      init : function () {
         // call the init function of the parent
         UIComponent.prototype.init.apply(this, arguments);
      }
   });
});
```
webapp/component.js Step 2

```js
sap.ui.define([
   "sap/ui/core/UIComponent",
   "sap/ui/model/json/JSONModel",
   "sap/ui/model/resource/ResourceModel"
], function (UIComponent, JSONModel, ResourceModel) {
   "use strict";
   return UIComponent.extend("sap.ui.demo.walkthrough.Component", {
      metadata : {
         "rootView": {
            "viewName": "sap.ui.demo.walkthrough.view.App",
            "type": "XML",
            "async": true,
            "id": "app"
         }
      },
      init : function () {
         // call the init function of the parent
         UIComponent.prototype.init.apply(this, arguments);
         // set data model
         var oData = {
            recipient : {
               name : "World"
            }
         };
         var oModel = new JSONModel(oData);
         this.setModel(oModel);

         // set i18n model
         var i18nModel = new ResourceModel({
            bundleName: "sap.ui.demo.walkthrough.i18n.i18n"
         });
         this.setModel(i18nModel, "i18n");
      }
   });
});
```

### Questions:

1. I don't understand the below, its the description provided for the Component file.

> We create an initial Component.js file in the webapp folder that will hold our application ?> setup. The init function of the component is automatically invoked by SAPUI5 when the component is instantiated. Our component inherits from the base class sap.ui.core.UIComponent and it is obligatory to make the super call to the init function of the base class in the overridden init method.

## Step 10: Descriptor for Applications

This step separates application-specific configuration settings from the application coding as a result will make the app more flexible; this is because all SAP Fiori applications are realized as components and come with a descriptor file in order to be hosted in the SAP Fiori launchpad.

A new JSON file is added to the root webapp/manifest.json 

```json
{
  "_version": "1.12.0",
  "sap.app": {
	"id": "sap.ui.demo.walkthrough",
	"type": "application",
	"i18n": "i18n/i18n.properties",
	"title": "{{appTitle}}",
	"description": "{{appDescription}}",
	"applicationVersion": {
	  "version": "1.0.0"
	}
  },
  "sap.ui": {
	"technology": "UI5",
	"deviceTypes": {
		"desktop": true,
		"tablet": true,
		"phone": true
	}
  },
  "sap.ui5": {
	"rootView": {
		"viewName": "sap.ui.demo.walkthrough.view.App",
		"type": "XML",
		"async": true,
		"id": "app"
	},
	"dependencies": {
	  "minUI5Version": "1.60",
	  "libs": {
		"sap.m": {}
	  }
	},
	"models": {
	  "i18n": {
		"type": "sap.ui.model.resource.ResourceModel",
		"settings": {
		  "bundleName": "sap.ui.demo.walkthrough.i18n.i18n",
		  "supportedLocales": [""],
		  "fallbackLocale": ""
		}
	  }
	}
  }
}
```

The manifest file above contains all the global application settings and parameters. The manifest files is called the descriptor for applications, components and libraries and is also referred to as "descriptor" or "app descriptor" when used for applications. It is stored in the webapp fodler and read by SAPUI5 to instantiate the component. Above's example are three important sections defined by namespace, below is more detail on what they mean:

- sap.app
  - The sap.app namespace contains the following application-specific attributes: 
    - id (mandatory): The namespace of our application component
      - The ID must not exceed 70 characters. It must be unique and must correspond to the component ID/namespace.
    - type: Defines what we want to configure, here: an application
    - i18n: Defines the path to the resource bundle file
    - title: Title of the application in handlebars syntax referenced from the app's resource bundle
    - description: Short description text what the application does in handlebars syntax referenced from the app's resource bundle
    - applicationVersion: The version of the application to be able to easily update the application later on

- sap.ui
  - The sap.ui namespace contributes the following UI-specific attributes:
  - technology: This value specifies the UI technology; in our case we use SAPUI5
  - deviceTypes: Tells what devices are supported by the app: desktop, tablet, phone (all true by default)

- sap.ui5
  - The sap.ui5 namespace adds SAPUI5-specific configuration parameters that are automatically processed by SAPUI5. The most important parameters are:
    - rootView: If you specify this parameter, the component will automatically instantiate the view and use it as the root for this component
    - dependencies: Here we declare the UI libraries used in the application
    - models: In this section of the descriptor we can define models that will be automatically instantiated by SAPUI5 when the app starts. Here we can now define the local resource bundle. We define the name of the model "i18n" as key and specify the bundle file by namespace. As in the previous steps, the file with our translated texts is stored in the i18n folder and named i18n.properties. We simply prefix the path to the file with the namespace of our app. The manual instantiation in the app component's init method will be removed later in this step. The supportedLocales and fallbackLocale properties are set to empty strings, as in this tutorial our demo app uses only one i18n.properties file for simplicity, and we'd like to prevent the browser from trying to load additional i18n_*.properties files based on your browser settings and your locale.

webapp\index.html

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>SAPUI5 Walkthrough</title>
	<script
		id="sap-ui-bootstrap"
		src="https://openui5.hana.ondemand.com/resources/sap-ui-core.js"
		data-sap-ui-theme="sap_belize"
		data-sap-ui-resourceroots='{
			"sap.ui.demo.walkthrough": "./"
		}'
		data-sap-ui-oninit="module:sap/ui/core/ComponentSupport"
		data-sap-ui-compatVersion="edge"
		data-sap-ui-async="true">
	</script>
</head>
<body class="sapUiBody" id="content">
	<div data-sap-ui-component data-name="sap.ui.demo.walkthrough" data-id="container" data-settings='{"id" : "walkthrough"}'></div>
</body>
</html>
```

Above declares the component in the body of the index.html file. In the bootstrapping script of the index file ComponentSupport module is enabled. The component is then declared in the body via a div. This will instantiate the component when the onInit event is executed.

webapp/i18n/i18n.properties

```properties
# App Descriptor
appTitle=Hello World
appDescription=A simple walkthrough app that explains the most important concepts of SAPUI5

# Hello Panel
showHelloButtonText=Say Hello
helloMsg=Hello {0}
```

Above is the resource bundle file where text for the app is added and comments is used to seperate the bundle texts (App Descriptor and Hello Panel).

```js
sap.ui.define([
   "sap/ui/core/UIComponent",
   "sap/ui/model/json/JSONModel"
], function (UIComponent, JSONModel) {
   "use strict";
   return UIComponent.extend("sap.ui.demo.walkthrough.Component", {
      metadata : {
            manifest: "json"
      },
      init : function () {
         // call the init function of the parent
         UIComponent.prototype.init.apply(this, arguments);
         // set data model
         var oData = {
            recipient : {
               name : "World"
            }
         };
         var oModel = new JSONModel(oData);
         this.setModel(oModel);
      }
   });
});
```

Finally above's metadata section the rootview property is replaced with the property key manifest and the value josn. This defines a reference to the descriptor that will be loaded and parsed automatically when the component is instantiated.

## Step 11: Pages and Panels

This step improves the look of the app by adding structure to it using the sap.m library.

```xml
<mvc:View
   controllerName="sap.ui.demo.walkthrough.controller.App"
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc"
  displayBlock="true">
   <App>
      <pages>
         <Page title="{i18n>homePageTitle}">
            <content>
               <Panel
                  headerText="{i18n>helloPanelTitle}">
                  <content>

                     <Button
                        text="{i18n>showHelloButtonText}"
                        press=".onShowHello"/>
                     <Input
                        value="{/recipient/name}"
                        description="Hello {/recipient/name}"
                        valueLiveUpdate="true"
                        width="60%"/>
                  </content>
               </Panel>
            </content>
         </Page>
      </pages>
   </App>
</mvc:View>
```

We put both the input field and the button inside a containing control called sap.m.Page. The page provides an aggregation to 0..N other controls called content. It also displays the title attribute in a header section on top of the content. The page itself is placed into the pages aggregation of another control called sap.m.App which does the following important things for us:

- It writes a bunch of properties into the header of the index.html that are necessary for proper display on mobile devices.
- It offers functionality to navigate between pages with animations.

```properties
# App Descriptor
appTitle=Hello World
appDescription=A simple walkthrough app that explains the most important concepts of SAPUI5

# Hello Panel
showHelloButtonText=Say Hello
helloMsg=Hello {0}
homePageTitle=Walkthrough
helloPanelTitle=Hello World
```

The above are the key/value pairts referred to in the xml code above.

## Step 12: Shell Control as Container

## Step 13: Margins and Paddings

## Step 14: Custom CSS and Theme Colors 

## Step 15: Nested Views

Panel content is getting complex, in this step the panel content is moved to a separate view. By doing this the application structure is easier to understand and individual parts of the app can be used.

Currently below is what the webapp/view/app.view.xml file looks like:

```xml
<mvc:View xmlns="sap.m" 
          xmlns:mvc="sap.ui.core.mvc" 
          controllerName="sap.ui.demo.walkthrough.controller.App" 
          displayBlock="true">
  <Shell> 
    <App class="myAppDemoWT">
      <pages>
        <Page title="{i18n&gt;homePageTitle}">
          <content>
            <Panel 
                  headerText="{i18n&gt;helloPanelTitle}"
                  class="sapUiResponsiveMargin"
                  width="auto">
              <content>
                <!-- task 3 xml file -->
                <!-- <Text text="Hello from the XML file!"/> -->
                <!-- task 4 -->
                <Button text="{i18n&gt;showHelloButtonText}" 
                        press=".onShowHello"
                        class="myCustomButton"/>
                <Input  value="{/recipient/name}" 
                        valueLiveUpdate="true" 
                        width="60%"/>
                <FormattedText
                        htmlText="Hello {/recipient/name}"
                        class="sapUiSmallMargin sapThemeHighlight-asColor myCustomText"/>
              </content>
            </Panel>
          </content>
        </Page>
      </pages>
    </App>
  </Shell>
</mvc:View>
```

Below is the panel content refactored:

```xml
<mvc:View xmlns="sap.m" 
          xmlns:mvc="sap.ui.core.mvc" 
          controllerName="sap.ui.demo.walkthrough.controller.App" 
          displayBlock="true">
  <Shell> 
    <App class="myAppDemoWT">
      <pages>
        <Page title="{i18n&gt;homePageTitle}">
          <content>
            <mvc:XMLView viewName="sap.ui.demo.walkthrough.view.HelloPanel"/>
          </content>
        </Page>
      </pages>
    </App>
  </Shell>
</mvc:View>
```

The above now points to a new XML file that holds the content that was originally there:

webapp/view/hellopanel.view.xml

```xml
<mvc:View
   controllerName="sap.ui.demo.walkthrough.controller.HelloPanel"
   xmlns="sap.m"
   xmlns:mvc="sap.ui.core.mvc">
   <Panel
      headerText="{i18n>helloPanelTitle}"
      class="sapUiResponsiveMargin"
      width="auto" >
      <content>
         <Button
            text="{i18n>showHelloButtonText}"
            press=".onShowHello"
            class="myCustomButton"/>
         <Input
            value="{/recipient/name}"
            valueLiveUpdate="true"
            width="60%"/>
         <FormattedText
            htmlText="Hello {/recipient/name}"
            class="sapUiSmallMargin sapThemeHighlight-asColor myCustomText"/>
      </content>
   </Panel>
</mvc:View>
```