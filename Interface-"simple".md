# Все запросы
1. метод: **GET**  
2. набор параметров для каждого типа запроса свой  

# Все ответы
Формат ответа:  
`{"type":"<status>", "data":"<data>"}`  
JSON, где:  
1. status - успех выполнения запроса success\warning\error  
2. data - определена для каждого типа запроса. Если **status** == [error, warning], то <data> - сообщение об ошибке\предупреждение  

Пример ошибки:  
`{"type":"error", "data":"Could not convert value 'None' to format 'float'"}`  
  
Пример предупрежедние:  
`{"type":"warning", "data":"Task in process"}`


# Сервисы
## Генерация изолиний
### Заказ расчетов
url: http://176.9.38.120/wps/simple/contour_lines/book  
Выполнить запрос с параметрами:  
1. minx
2. maxx
3. miny
4. maxy
5. interval - расстояние между изолиниями  

Успешный ответ:  
data - **uuid** запроса, по которому можно узнать о состоянии задачи  

### Получение результатов
url: http://176.9.38.120/wps/simple/check_result  
Выполнить запрос с параметрами:
1. uuid  

Успешный ответ:  
data - url на скачивание архива с изолиниями  

**пример:**  http://176.9.38.120/wps/isoline/index.html

## Генерация полигонов по линиям и точкам
### Заказ расчетов
url: http://176.9.38.120/wps/simple/lines2polygones/book  
Выполнить запрос с параметрами: 
1. lines - url по которому доступен geojson с линиями  
2. points- url по которому доступен geojson с точками  
3. year - число, год. Для построения полигонов будут выбраны только те точки и линии которые удовлетворяют условию
`UpperDat > year > LwDate `

_Пример:_  
`http://176.9.38.120/wps/simple/lines2polygones/book?lines=http://alisovenko.nextgis.com/api/resource/2364/geojson&points=http://alisovenko.nextgis.com/api/resource/2364/geojson&year=1900`  
_данный URL можно скопировать непосредственно в адресную строку браузера_   

Успешный ответ:  
data - **uuid** запроса, по которому можно узнать о состоянии задачи  

_Пример:_ 
`{"type":"success", "data":"57cdccbc-28cc-11e7-8b08-00163e5cdd44"}`  
_57cdccbc-28cc-11e7-8b08-00163e5cdd44 - uuid запроса, который будет использоваться для проверки результата_     

### Получение результатов
url: http://176.9.38.120/wps/simple/check_result  
Выполнить запрос с параметрами:
1. uuid    

_Пример:_  
`http://176.9.38.120/wps/simple/check_result?uuid=57cdccbc-28cc-11e7-8b08-00163e5cdd44`  
_данный URL можно скопировать непосредственно в адресную строку браузера_  

Успешный ответ:  
data - url на скачивание архива с полигонами  

_Пример:_   
`{"type":"success", "data":"http://176.9.38.120/wps/outputs/polygonesF9sJeD.zip"}`

## Получение значения по растру
### Заказ расчетов
url: http://176.9.38.120/wps/simple/value_from_raster/book  
Выполнить запрос с параметрами: 
1. x  
2. y  

Успешный ответ:  
data - **uuid** запроса, по которому можно узнать о состоянии задачи  

### Получение результатов
url: http://176.9.38.120/wps/simple/check_result  
Выполнить запрос с параметрами:
1. uuid  
  
Успешный ответ: 
data - числовое значение