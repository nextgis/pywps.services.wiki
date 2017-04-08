Использую плагин для firefox - HttpRequester

Запросы нужно отправлять на url: http://176.9.38.120/wps/  
! слэш в конце обязательно

Ответы всегда в формате XML


1. Получить информацию по всем сервисам (ProcessOfferings)  
Или GET запрос:  
http://176.9.38.120/wps/?Request=GetCapabilities&Version=1.0.0&Service=WPS  
Или POST c телом:  
`<?xml version="1.0" encoding="UTF-8"?>`
`<wps:GetCapabilities xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 ../wpsGetCapabilities_request.xsd" service="WPS">`
    `<wps:AcceptVersions>`
        `<ows:Version>1.0.0</ows:Version>`
    `</wps:AcceptVersions>`
`</wps:GetCapabilities>`

2. Инфа по конкретному сервису (lines2polygones)
GET:  
http://176.9.38.120/wps/?Request=DescribeProcess&Service=WPS&Identifier=lines2polygones&Version=1.0.0  
POST:  
`<?xml version="1.0" encoding="UTF-8"?>`
`<DescribeProcess xmlns="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 ../wpsDescribeProcess_request.xsd" service="WPS" version="1.0.0">`
    `<ows:Identifier>lines2polygones</ows:Identifier>`
`</DescribeProcess>`

3. Запустить расчеты (lines2polygones)
POST:  
`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`
`<wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 ../wpsExecute_request.xsd">`
	`<ows:Identifier>lines2polygones</ows:Identifier>`
	`<wps:DataInputs>`
        `<wps:Input>`
			`<ows:Identifier>geojson_lines</ows:Identifier>`
			`<ows:Title>GEOJSON Lines</ows:Title>`
			`<wps:Reference xlink:href="http://alisovenko.nextgis.com/api/resource/2378/geojson"/>`
		`</wps:Input>`
        `<wps:Input>`
			`<ows:Identifier>geojson_points</ows:Identifier>`
			`<ows:Title>GEOJSON Lines</ows:Title>`
			`<wps:Reference xlink:href="http://alisovenko.nextgis.com/api/resource/2380/geojson"/>`
		`</wps:Input>`
	`</wps:DataInputs>`
    `<wps:ResponseForm>`
       `<wps:ResponseDocument status="true" storeExecuteResponse="true">`
         `<wps:Output asReference="true">`
           `<ows:Identifier>polygones</ows:Identifier>`
         `</wps:Output>`
       `</wps:ResponseDocument>`
    `</wps:ResponseForm>`
`</wps:Execute>`

В ответ придет XML в котором нужно искать:  
statusLocation="http://176.9.38.120/wps/outputs/93a80cd0-1c9b-11e7-8b08-00163e5cdd44.xml"  
  
ссылка с результатами - это XML файлик  


3.1. Запустить расчеты (value_from_raster)
POST:   
`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`
`<wps:Execute service="WPS" version="1.0.0" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 ../wpsExecute_request.xsd">`
	`<ows:Identifier>value_from_raster</ows:Identifier>`
	`<wps:DataInputs>`
        `<wps:Input>`
			`<ows:Identifier>x</ows:Identifier>`
			`<ows:Title>X</ows:Title>`
			`<wps:Data>`
				`<wps:LiteralData>45</wps:LiteralData>`
			`</wps:Data>`
		`</wps:Input>`
        `<wps:Input>`
			`<ows:Identifier>y</ows:Identifier>`
			`<ows:Title>Y</ows:Title>`
			`<wps:Data>`
				`<wps:LiteralData>45</wps:LiteralData>`
			`</wps:Data>`
		`</wps:Input>`
	`</wps:DataInputs>`
    `<wps:ResponseForm>`
       `<wps:ResponseDocument status="true" storeExecuteResponse="true">`
         `<wps:Output asReference="true">`
           `<ows:Identifier>value</ows:Identifier>`
         `</wps:Output>`
       `</wps:ResponseDocument>`
    `</wps:ResponseForm>`
`</wps:Execute>`

В ответ придет XML в котором нужно искать:  
statusLocation="http://176.9.38.120/wps/outputs/93a80cd0-1c9b-11e7-8b08-00163e5cdd44.xml"  


4. По ссылке с результатами:
Там все достаточно понятно




