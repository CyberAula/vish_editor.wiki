&nbsp;  
  
This section describes how ViSH Editor internal events are handled, and how external web applications can communicate and interact with the ViSH Editor tool or with any learning object created using ViSH Editor.

* Any internal module of ViSH Editor can (and should) notify their events to the **Events Notifier** module.
* Any module interested in listen to some event, can register callbacks using the **Events Notifier API**.


External web applications can communicate with ViSH Editor using the **ViSH Editor Iframe API**, an extremely lightweight JavaScript library. This way, a communication channel can be stablished between the external app and ViSH Editor through an **iframe** (according to the [HTML5 Web Messaging specification](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)). The module of ViSH Editor in charge of handle these communications is the **Iframe Messenger** module.

An application that uses the Iframe API can:  
* Listen to any ViSH Editor event.
* Control the learning objects and the ViSH Editor tool.

&nbsp;  

The following schema ilustrates the operation of the whole process:  

&nbsp;  


### Schema   

[[/images/VishEditorMessengerSchema.jpg]] 

&nbsp;  