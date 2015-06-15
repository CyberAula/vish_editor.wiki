# ViSH Editor API

Any external web application can communicate with ViSH Editor using the **ViSH Editor Iframe API** (download file [here](https://raw.githubusercontent.com/ging/vish_editor/master/js/VISH.IframeAPI.js)), an extremely lightweight JavaScript library. Using this API, a communication channel can be stablished between the external app and ViSH Editor through an **iframe** according to the [HTML5 Web Messaging specification](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). 

An application that uses the Iframe API can:  
* Listen to any ViSH Editor event.
* Control the learning objects and the ViSH Editor tool.

&nbsp;  


The following table lists all the available methods:

| Key           | Description |
|:-------------:|:-------------|
| init(options)  | Init the API and connect to the ViSH Editor application (see examples for details). |
| isConnected | Returns 'true' if the web application is connected with ViSH Editor. |
| registerCallback("eventName",function)  | Register a listener/function for a specific event. Available events are listed in the [VISH.IframeAPI.js](https://github.com/ging/vish_editor/blob/master/js/VISH.IframeAPI.js) file in the _VISH.Constant.Event_ object. |
| unregisterCallback("eventName") | Unregister a listener for an event. |
| sendMessage(iframeMessage,iframeId) | Send a message using the API. |
| goToSlide(slideNumber) | Go to a specific slide. |
| openSubslide(slideId) | Open a subslide. |
| closeSubslide(slideId) | Close a subslide. |
 
An example of how to use the API is provided here: [https://github.com/ging/vish_editor/blob/master/examples/API/framed_api.html](https://github.com/ging/vish_editor/blob/master/examples/API/framed_api.html) .

&nbsp; 

If you are insterested in more information about how works the **ViSH Editor Messenger**, you can see this [guide](https://github.com/ging/vish_editor/wiki/ViSH-Editor-Messenger).