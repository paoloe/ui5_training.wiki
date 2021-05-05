# UI5 Training Wiki
_Supporting documentation for all the walkthrough steps and any additional learning._

## Table of Contents:
[1. Steps 1 to 7](https://github.com/paoloe/ui5_training/wiki/Steps-1-to-7)

# Walkthrough Steps

# Supporting Documentation: Steps 1 - 7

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