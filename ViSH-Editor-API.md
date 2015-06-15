Any external web application can communicate with ViSH Editor using the **ViSH Editor Iframe API**, an extremely lightweight JavaScript library. Using this API, a communication channel can be stablished between the external app and ViSH Editor through an **iframe** according to the [HTML5 Web Messaging specification](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). 

An application that uses the Iframe API can:  
* Listen to any ViSH Editor event.
* Control the learning objects and the ViSH Editor tool.

The following table lists all the available methods:

| Key           | Description |
|:-------------:|:-------------|
| registerCallback("eventName",function)  | Register a listener/function for a specific event. Available events are listed in the [VISH.IframeAPI.js](https://github.com/ging/vish_editor/blob/master/js/VISH.IframeAPI.js) file in the _VISH.Constant.Event_ object. |
| unRegisterCallback("eventName") | Unregister a listener for an event. |
| sendMessage(iframeMessage,iframeId) | Send a message using the API. |
| goToSlide(slideNumber) | Go to a specific slide. |
| openSubslide(slideId) | Open a subslide. |
| closeSubslide(slideId) | Close a subslide. |
&nbsp;  


The following schema ilustrates the operation of the whole process:  

This section describes how ViSH Editor internal events are handled, and how external web applications can communicate and interact with the ViSH Editor tool or with any learning object created using ViSH Editor.

* Any internal module of ViSH Editor can (and should) notify their events to the **Events Notifier** module.
* Any module interested in listen to some event, can register callbacks using the **Events Notifier API**.

The module of ViSH Editor in charge of handle these communications is the **Iframe Messenger** module.

&nbsp;  


### Schema   

[[/images/VishEditorMessengerSchema.jpg]] 

&nbsp;  