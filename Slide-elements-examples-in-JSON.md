A basic example of a Vish Editor presentation can be found [here](https://github.com/ging/vish_editor/wiki/Basic-presentation-example-in-JSON), it shows the basic JSON structure of a presentation and its slides.
However, there is a great diversity of contents that can be inserted in a presentation, each of which has its own definition in JSON.
In this document, we collect and explain some of the elements that can be included in a slide.  

### Text  
```javascript
{
	"id":"article1_zone2",
	"type":"text",
	"areaid":"header",
	"body":"Hello World"
}
```

### Image  
```javascript
{
	"id":"article1_zone1",
	"type":"image",
	"areaid":"left",
	"body":"http://vishub.org/pictures/312.jpeg",
	"style":"position: relative; width:117.1%; height:109.5%; top:-4.7%; left:-2.3%;"
}
```

### HTML5 Video  
```javascript
{
	"id":"article9_zone2",
	"type":"video",
	"areaid":"left",
	"poster":".../vishEditor/images/example_poster_image.jpg",
	"style":"position: relative; width:100%; height:100%; top:-3.125%; left:0.14%;",
	"sources":"[{ \\"type\\": \\"video/webm\\", \\"src\\": \\"http://vishub.org/videos/325.webm\\"},
                    { \\"type\\": \\"video/mp4\\", \\"src\\": \\"http://vishub.org/videos/325.mp4\\"}]"
}
```
Noticed that the sources field is defined as another JSON object with the following structure:  
```javascript
{
[
	{ 
		"type": "video/webm", 
		"src": "http://vishub.org/videos/325.webm"
	},{ 
		"type": "video/mp4",  
		"src": "http://vishub.org/videos/325.mp4" 
	}
]
}
```

### Generic Objects 
Any embeddable content defined by its URL can be included with the "object" type.   
In order to provides a better integration, ViSH Editor automatically recognizes and gives special treatment to some contents like Youtube videos, PDF documents or flash files.  
If a content can't be recognize, it will be embeded as an iframe.  
```javascript
{
	"id":"article5_zone1",
	"type":"object",
	"areaid":"center",
	"body":"<iframe src=\\"http://en.wikipedia.org?wmode=transparent\\" 
                 id=\\"resizableunicID7\\" class=\\"t10_object\\" wmode=\\"transparent\\"></iframe>",
	"style":"position: relative; width:100%; height:100%; top:0%; left:0%;"
}
```