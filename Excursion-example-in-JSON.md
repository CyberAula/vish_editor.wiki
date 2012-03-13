```javascript
var samples = {
                'id'            :  '1',
                'title'         :  'Nanoyou',
                'description'   :  'This excursion is about nanotechnology',
                'author'        :  'Enrique Barra',
                'slides'        : [
		{
			'id'       : 'vish1',
                        'author'   : 'John Doe',
			'template' : 't1',
			'elements':[
				{
                                        'id'     : '315',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Ejemplo de flora'
				},
				{
                                        'id'     : '316',
					'type'   : 'text',
					'areaid' : 'left',
					'body'   : '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas orci nisl, euismod a posuere ac, commodo quis ipsum. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Donec sollicitudin risus laoreet velit dapibus bibendum. Nullam cursus sollicitudin hendrerit. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nunc ullamcorper tempor bibendum. Morbi gravida pretium leo, vitae scelerisque quam mattis eu. Sed hendrerit molestie magna, sit amet porttitor nulla facilisis in. Donec vel massa mauris, sit amet condimentum lacus.</p>'
				},
				{
                                        'id'     : '317',
					'type'   : 'image',
					'areaid' : 'right',
					'body'   : 'http://www.asturtalla.com/arbol.jpg'		
				}
			]
		},
		{
			'id'       :'vish2',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '318',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Ejemplo de fauna...'
				},
				{
                                        'id'     : '319',
					'type'   : 'image',
					'areaid' : 'center',
					'body'   : 'http://www.absoluthuelva.com/wp-content/uploads/2009/03/donana.jpg'		
				}
			]
		},
		{
			'id'       :'vish3',
			'template' :'t1',
			'elements':[
				{
                                        'id'     : '320',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Sensores'
				},
				{
                                        'id'     : '321',
					'type'   : 'text',
					'areaid' : 'left',
					'body'   : '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas orci nisl, euismod a posuere ac, commodo quis ipsum. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Donec sollicitudin risus laoreet velit dapibus bibendum. Nullam cursus sollicitudin hendrerit. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Nunc ullamcorper tempor bibendum. Morbi gravida pretium leo, vitae scelerisque quam mattis eu. Sed hendrerit molestie magna, sit amet porttitor nulla facilisis in. Donec vel massa mauris, sit amet condimentum lacus.</p>'
				},
				{
                                        'id'     : '322',
					'type'   : 'image',
					'areaid' : 'right',
					'body'   : 'http://www.satec.es/es-ES/NuestraActividad/CasosdeExito/PublishingImages/IMG%20Do%C3%B1ana/do%C3%B1ana_fig2.png'		
				}
			]
		},
		{
			'id'       :'vish4',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '333',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Puesta de sol...'
				},
				{
                                        'id'     : '345',
					'type'   : 'image',
					'areaid' : 'left',
					'body'   : 'http://www.viajes.okviajar.es/wp-content/uploads/2010/11/parque-donana.jpg'		
				}
			]
		},
		{
			'id'       :'vish5',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '345',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Experimento virtual1'
				},
				{
                                        'id'     : '365',
					'type'   : 'swf',
					'areaid' : 'left',
					'body'   : 'swf/virtualexperiment_1.swf'		
				}
			]
		},
                {
			'id'       :'vish6',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '375',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Experimento virtual2'
				},
				{
                                        'id'     : '395',
					'type'    : 'applet',
					'areaid'  : 'left',
					'archive' : 'Wave.class', //archive param of the applet
					'code'    : 'Wave.class',
					'width'   : 200,
					'height'  : 150,
					'params'  : '<param name=image value="Banna.jpg"><param name=horizMotion value=0.03>'
				}
			]
		},
		{
			'id'       :'vish7',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '5315',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Experimento virtual3'
				},
				{
                                        'id'     : '6315',
					'type'    : 'applet',
					'areaid'  : 'left',
					'archive' : 'applets/Clock.class', //archive param of the applet
					'code'    : 'Clock.class',
					'width'   : 310,
					'height'  : 160,
					'params'  : '<PARAM NAME=text VALUE="#00ff"><PARAM NAME=bgcolor VALUE="#00aaaa"><PARAM NAME=bordersize VALUE="35"><PARAM NAME=border_outside VALUE="#00ffaa"><PARAM NAME=border_inside VALUE="#0000FF"><PARAM NAME=fonttype VALUE="0"><PARAM NAME="GMT" VALUE="true"><PARAM NAME="correction" VALUE="3600000">'
				}
			]
		},	
		{
			'id'       :'vish8',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '7315',
					'type'        : 'flashcard',
					'areaid'      : 'center',
					'canvasid'    : 'myCanvas',
					'jsoncontent' : '{"name": "myFirstFlashcard","description": "flashcard explanation","type": "flashcard","backgroundSrc": "media/images/background.jpg","pois": [{"id": 1,"x": 200,"y": 325,"templateNumber": 0,"zonesContent": [{"type": "text","content": "El tantalio o t�ntalo es un elemento qu�mico de n�mero at�mico 73, que se sit�a en el grupo 5 de la tabla peri�dica de los elementos. Su s�mbolo es Ta. Se trata de un metal de transici�n raro, azul gris�ceo, duro, que presenta brillo met�lico y resiste muy bien la corrosi�n. Se encuentra en el mineral tantalita. Es fisiol�gicamente inerte, por lo que, entre sus variadas aplicaciones, se puede emplear para la fabricaci�n de instrumentos quir�rgicos y en implantes. En ocasiones se le llama t�ntalo, pero el �nico nombre reconocido por la Real Academia Espa�ola es tantalio."}]},{"id": 2,"x": 458,"y": 285,"templateNumber": 1,"zonesContent": [{"type": "text","content": "Image shows silver rock"},{"type": "image","content": "media/images/3.jpg"}]},{"id": 3,"x": 658,"y": 285,"templateNumber": 0,"zonesContent": [{"type": "video","content": [{"mimetype": "video/webm","src": "media/videos/video1.webm"},{"mimetype": "video/mp4","src": "http://video-js.zencoder.com/oceans-clip.mp4"}]}]},{"id": 4,"x": 458,"y": 457,"templateNumber": 2,"zonesContent": [{"type": "text","content": "Image shows silver rock"},{"type": "empty","content": ""},{"type": "text","content": "El tantalio o t�ntalo es un elemento qu�mico de n�mero at�mico 73, que se sit�a en el grupo 5 de la tabla peri�dica de los elementos. Su s�mbolo es Ta. Se trata de un metal de transici�n raro, azul gris�ceo, duro, que presenta brillo met�lico y resiste muy bien la corrosi�n. Se encuentra en el mineral tantalita. Es fisiol�gicamente inerte, por lo que, entre sus variadas aplicaciones, se puede emplear para la fabricaci�n de instrumentos quir�rgicos y en implantes. En ocasiones se le llama t�ntalo, pero el �nico nombre reconocido por la Real Academia Espa�ola es tantalio."}]}]}',
					'js'          : 'js/mods/fc/VISH.Mods.fc.js'
				}
			]
		},
		{
			'id'       :'vish9',
			'template' :'t2',
			'elements':[				
				{
                                        'id'     : '8315',
					'type'        : 'flashcard',
					'areaid'      : 'center',
					'canvasid'    : 'myCanvas2',
					'jsoncontent' : '{"name": "myFirstFlashcard","description": "flashcard explanation","type": "flashcard","backgroundSrc": "media/images/background2.png","pois": [{"id": 1,"x": 200,"y": 325,"templateNumber": 0,"zonesContent": [{"type": "text","content": "texto texto texto"}]},{"id": 2,"x": 458,"y": 285,"templateNumber": 1,"zonesContent": [{"type": "text","content": "Image shows silver rock"},{"type": "image","content": "media/images/plata.jpg"}]},{"id": 3,"x": 658,"y": 285,"templateNumber": 0,"zonesContent": [{"type": "video","content": [{"mimetype": "video/webm","src": "media/videos/video1.webm"},{"mimetype": "video/mp4","src": "http://video-js.zencoder.com/oceans-clip.mp4"}]}]},{"id": 4,"x": 458,"y": 457,"templateNumber": 2,"zonesContent": [{"type": "text","content": "Image shows silver rock"},{"type": "empty","content": ""},{"type": "text","content": "texto 2 texto 2."}]}]}',
					'js'          : 'js/mods/fc/VISH.Mods.fc.js'
				}
			]
		},
		{
			'id'       :'vish10',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '9315',
					'type'     : 'openquestion',
					'areaid'   : 'header',
					'body'     : 'Do you like this slide?',
					'posturl'  : 'http://localhost/quiz/adfklkdf'
				}
			]
		},
		{
			'id'       :'vish11',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '3215',
					'type'     : 'mcquestion',
					'areaid'   : 'header',
					'body'     : 'Do you like this slide?',
					'posturl'  : 'http://localhost/quiz/adfklkdf',
					'options'  : [
						'yes',
						'no',
						'maybe'
					],
					'rightanswer' : 0
				}
			]
		},
{
			'id'       :'vish12',
			'template' :'t2',
			'elements':[
				{
                                        'id'     : '13215',
					'type'   : 'text',
					'areaid' : 'header',
					'body'   : 'Sublime HTML5 video!'
				},       
				{
                                        'id'     : '23215',
					'type'   : 'video',
					'areaid' : 'center',
					'controls' : true,
					'autoplay' : false,
					'loop' : false,
					'poster' : "http://d1p69vb2iuddhr.cloudfront.net/assets/www/demo/midnight_sun_800-e460322294501e1d5db9ab3859dd859a.jpg",
					'sources': '[{ "mimetype": "video/webm", "src": "http://media.jilion.com/videos/demo/midnight_sun_sv1_720p.webm"},{"mimetype": "video/mp4","src": "http://media.jilion.com/videos/demo/midnight_sun_sv1_360p.mp4"}]'
				}
			]
		}		
		]
};
```