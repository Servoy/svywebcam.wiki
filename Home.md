Welcome to the svywebcam wiki!

This wiki provides comprehensive documentation for using the **svywebcam ** web-component, which allows you to utilize the browser's webcam within Servoy's NGClient.

# Getting Started
First import the component using one of the release [binaries](https://github.com/Servoy/svywebcam/releases) or via Servoy's Web Package Manager.

If you would like to see the component in an example install the included solution, [webCamExample.servoy](https://github.com/Servoy/svywebcam/releases).

# Example Usage
First add the component to a form by dragging it into the form using the Palette Wizard.  It should be under svywebcam section.

//setup an event handler for getBase64Data for the component.  This is a callback function that will return data of snapshots.

//You can then call the api method setOptions to change how the snapshot will look like.
elements.webcam.setOptions(options);
```

//Finally capture an image using capture.  This will call the getBase64Data handler and return your data.
elements.webcam.capture();
```

# API Documentation 

## Method Summary
### setOptions
Setup the component's options.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object| option | options object | Required

Default options : 

