Welcome to the svywebcam wiki!

This wiki provides comprehensive documentation for using the **svywebcam ** web-component, which allows you to utilize the browser's webcam within Servoy's NGClient.

# Getting Started
First import the component using one of the release [binaries](https://github.com/Servoy/svywebcam/releases) or via Servoy's Web Package Manager.

If you would like to see the component in an example install the included solution, [webCamExample.servoy](https://github.com/Servoy/svywebcam/releases).

# Example Usage
First add the component to a form by dragging it into the form using the Palette Wizard.  It should be under svywebcam section.

//You can then call the api to set the options
elements.webcam.setOptions(options);
```

//Capture an image and utilize the callback function to return data
eelements.webcam.capture(options);
```

# API Documentation 

## Method Summary
### setOptions
Setup the component's options.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object| option | options object | Required
