NGW sandbox instance - try whatever you like: http://testing.gis.to

* Ресуры https://github.com/nextgis/nextgisweb/blob/2/nextgisweb/resource/api.py
* Feature Layer https://github.com/nextgis/nextgisweb/blob/2/nextgisweb/feature_layer/api.py


# Get resource information

```
GET http://<ngw url>/resource/-/child/   - корневой ресурс (список)
GET http://<ngw url>/resource/-/child/0  - корневой ресурс (объект)
GET http://<ngw url>/resource/0/child/   - список дочерних ресурсов ресурса 0 (список)
GET http://<ngw url>/resource/0/child/8  - ресурс 8 (объект)
```

# GET store data for Dojo trees (xhr)

```
GET http://<ngw url>/resource/store/             - плоский список всех ресурсов (список)
GET http://<ngw url>/resource/store/8            - ресурс 8 (объект)
GET http://<ngw url>/resource/store/?id=8        - ресурс 8 (объект), то же самое, что и предыдущий запрос
GET http://<ngw url>/resource/store/?parent_id=8 - список дочерних объектов объекта 8 (список)
```

# Resource types
Типы ресурсов (cls) имеют следующий состав:
* resource_group
* postgis_layer
* wmsserver_service
* baselayers
* postgis_connection
* webmap
* wfsserver_service
* vector_layer
* raster_layer
* vector_style
* raster_style
* file_bucket

Проверить состав ресурсов можно следующим запросом:
```http
GET http://<ngw url>/resource/schema
```
Это запрос REST API поэтому в заголовке HTTP запроса должно быть обязательно прописано: Accept: */*

Пример результата запроса представлен ниже:
```json
{
  "resources": {
    "mapserver_style": {
      "identity": "mapserver_style", 
      "label": "\u0421\u0442\u0438\u043b\u044c MapServer", 
      "scopes": [
        "resource", 
        "data", 
        "metadata"
      ]
    }, 
    "postgis_connection": {
      "identity": "postgis_connection", 
      "label": "\u0421\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435 PostGIS", 
      "scopes": [
        "connection", 
        "resource", 
        "metadata"
      ]
    }, 
    "postgis_layer": {
      "identity": "postgis_layer", 
      "label": "\u0421\u043b\u043e\u0439 PostGIS", 
      "scopes": [
        "resource", 
        "datastruct", 
        "data", 
        "metadata"
      ]
    }, 
    "raster_layer": {
      "identity": "raster_layer", 
      "label": "\u0420\u0430\u0441\u0442\u0440\u043e\u0432\u044b\u0439 \u0441\u043b\u043e\u0439", 
      "scopes": [
        "resource", 
        "datastruct", 
        "data", 
        "metadata"
      ]
    }, 
    "raster_style": {
      "identity": "raster_style", 
      "label": "\u0420\u0430\u0441\u0442\u0440\u043e\u0432\u044b\u0439 \u0441\u0442\u0438\u043b\u044c", 
      "scopes": [
        "resource", 
        "data", 
        "metadata"
      ]
    }, 
    "resource": {
      "identity": "resource", 
      "label": "\u0420\u0435\u0441\u0443\u0440\u0441", 
      "scopes": [
        "resource", 
        "metadata"
      ]
    }, 
    "resource_group": {
      "identity": "resource_group", 
      "label": "\u0413\u0440\u0443\u043f\u043f\u0430 \u0440\u0435\u0441\u0443\u0440\u0441\u043e\u0432", 
      "scopes": [
        "resource", 
        "metadata"
      ]
    }, 
    "vector_layer": {
      "identity": "vector_layer", 
      "label": "\u0412\u0435\u043a\u0442\u043e\u0440\u043d\u044b\u0439 \u0441\u043b\u043e\u0439", 
      "scopes": [
        "resource", 
        "datastruct", 
        "data", 
        "metadata"
      ]
    }, 
    "webmap": {
      "identity": "webmap", 
      "label": "\u0412\u0435\u0431-\u043a\u0430\u0440\u0442\u0430", 
      "scopes": [
        "resource", 
        "webmap", 
        "metadata"
      ]
    }, 
    "wfsserver_service": {
      "identity": "wfsserver_service", 
      "label": "\u0421\u0435\u0440\u0432\u0438\u0441 WFS", 
      "scopes": [
        "resource", 
        "metadata"
      ]
    }, 
    "wmsclient_connection": {
      "identity": "wmsclient_connection", 
      "label": "\u0421\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435 WMS", 
      "scopes": [
        "connection", 
        "resource", 
        "metadata"
      ]
    }, 
    "wmsclient_layer": {
      "identity": "wmsclient_layer", 
      "label": "C\u043b\u043e\u0439 WMS", 
      "scopes": [
        "resource", 
        "datastruct", 
        "data", 
        "metadata"
      ]
    }, 
    "wmsserver_service": {
      "identity": "wmsserver_service", 
      "label": "\u0421\u0435\u0440\u0432\u0438\u0441 WMS", 
      "scopes": [
        "resource", 
        "metadata"
      ]
    }
  }, 
  "scopes": {
    "connection": {
      "identity": "connection", 
      "label": "\u0421\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u0435", 
      "permissions": {
        "connect": {
          "label": "\u0418\u0441\u043f\u043e\u043b\u044c\u0437\u043e\u0432\u0430\u043d\u0438\u0435 \u0441\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u044f"
        }, 
        "read": {
          "label": "\u0427\u0442\u0435\u043d\u0438\u0435 \u043f\u0430\u0440\u0430\u043c\u0435\u0442\u0440\u043e\u0432 \u0441\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u044f"
        }, 
        "write": {
          "label": "\u0417\u0430\u043f\u0438\u0441\u044c \u043f\u0430\u0440\u0430\u043c\u0435\u0442\u0440\u043e\u0432 \u0441\u043e\u0435\u0434\u0438\u043d\u0435\u043d\u0438\u044f"
        }
      }
    }, 
    "data": {
      "identity": "data", 
      "label": "\u0414\u0430\u043d\u043d\u044b\u0435", 
      "permissions": {
        "read": {
          "label": "\u0427\u0442\u0435\u043d\u0438\u0435"
        }, 
        "write": {
          "label": "\u0417\u0430\u043f\u0438\u0441\u044c"
        }
      }
    }, 
    "datastruct": {
      "identity": "datastruct", 
      "label": "\u0421\u0442\u0440\u0443\u043a\u0442\u0443\u0440\u0430 \u0434\u0430\u043d\u043d\u044b\u0445", 
      "permissions": {
        "read": {
          "label": "\u0427\u0442\u0435\u043d\u0438\u0435"
        }, 
        "write": {
          "label": "\u0417\u0430\u043f\u0438\u0441\u044c"
        }
      }
    }, 
    "metadata": {
      "identity": "metadata", 
      "label": "\u041c\u0435\u0442\u0430\u0434\u0430\u043d\u043d\u044b\u0435", 
      "permissions": {
        "read": {
          "label": "\u0427\u0442\u0435\u043d\u0438\u0435"
        }, 
        "write": {
          "label": "\u0417\u0430\u043f\u0438\u0441\u044c"
        }
      }
    }, 
    "resource": {
      "identity": "resource", 
      "label": "\u0420\u0435\u0441\u0443\u0440\u0441", 
      "permissions": {
        "change_permissions": {
          "label": "\u0423\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u043f\u0440\u0430\u0432\u0430\u043c\u0438 \u0434\u043e\u0441\u0442\u0443\u043f\u0430"
        }, 
        "create": {
          "label": "\u0421\u043e\u0437\u0434\u0430\u043d\u0438\u0435"
        }, 
        "delete": {
          "label": "\u0423\u0434\u0430\u043b\u0435\u043d\u0438\u0435"
        }, 
        "manage_children": {
          "label": "\u0423\u043f\u0440\u0430\u0432\u043b\u0435\u043d\u0438\u0435 \u0434\u043e\u0447\u0435\u0440\u043d\u0438\u043c\u0438 \u0440\u0435\u0441\u0443\u0440\u0441\u0430\u043c\u0438"
        }, 
        "read": {
          "label": "\u0427\u0442\u0435\u043d\u0438\u0435"
        }, 
        "update": {
          "label": "\u0418\u0437\u043c\u0435\u043d\u0435\u043d\u0438\u0435"
        }
      }
    }, 
    "webmap": {
      "identity": "webmap", 
      "label": "\u0412\u0435\u0431-\u043a\u0430\u0440\u0442\u0430", 
      "permissions": {
        "display": {
          "label": "\u041f\u0440\u043e\u0441\u043c\u043e\u0442\u0440"
        }
      }
    }
  }
}
```

# Authentication
Для авторизации необходимо послать POST запрос следующего вида. 
```
POST http://<ngw url>/login

login=<login>&password=<password>
```
При успешной аутентификации возвращается ответ с кодом 200 и Set-Cookie. Если подставлять cookie в следующие запросы, то пользователь будет считаться аутентифицированным.

Кроме того, в каждом запросе можно передавать аутентификационные данные (HTTP AUTH).
```
When the user agent wants to send the server authentication credentials it 
may use the Authorization header.

The Authorization header is constructed as follows:

    1. Username and password are combined into a string "username:password"
    2. The resulting string is then encoded using the RFC2045-MIME variant 
of Base64, except not limited to 76 char/line
    3. The authorization method and a space i.e. "Basic " is then put before 
the encoded string.

For example, if the user agent uses 'Aladdin' as the username and 'open 
sesame' as the password then the header is formed as follows:

Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
```

# Create resource

## Group

GUI url: http://testing.gis.to/resource/0/create?cls=resource_group

```json
POST http://<ngw url>/resource/0/child/

{"resource":
  {"cls":"resource_group",
   "parent":{"id":0},
   "display_name":"test",
   "keyname":"test_key",
   "description":"qqq"
  }
}
```
где в POST запросе передается JSON следующего состава:
* cls - тип (для группы должен быть "resource_group")
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/0 - {"id":0})
* display_name - имя группы (**обязательно**)
* keyname - ключ (не обязательно)
* description - описание, можно использовать html (не обязательно)

## PostGIS Connection

```json
POST http://<ngw url>/resource/0/child/

{
  "postgis_connection": {
    "database": "postgis", 
    "hostname": "localhost", 
    "password": "secret", 
    "username": "user"
  }, 
  "resource": {
    "cls": "postgis_connection", 
    "description": "The localhost PostGIS Connection", 
    "display_name": "localhost", 
    "keyname": "localhost_key", 
    "parent": {
      "id": 0
    }
  }
}
```
где в POST запросе передается JSON следующего состава:
* database - имя БД 
* hostname - адрес БД
* password - пароль 
* username - логин
* cls - тип (для группы должен быть "resource_group")
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/0 - {"id":0})
* display_name - имя подключения (**обязательно**)
* keyname - ключ (не обязательно)
* description - описание, можно использовать html (не обязательно)

## PostGIS Layer

```json
POST http://<ngw url>/resource/0/child/

{
  "postgis_layer": {
    "column_geom": "wkb_geometry", 
    "column_id": "ogc_fid", 
    "connection": {
      "id": 31
    }, 
    "fields": "update", 
    "geometry_type": null, 
    "schema": "thematic", 
    "srs": {
      "id": 3857
    }, 
    "table": "roads"
  }, 
  "resource": {
    "cls": "postgis_layer", 
    "description": null, 
    "display_name": "test", 
    "keyname": null, 
    "parent": {
      "id": 0
    }
  }
}
```
где в POST запросе передается JSON следующего состава:
* cls - тип (для группы должен быть "postgis_layer")
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/0 - {"id":0})
* display_name - имя слоя
* keyname - ключ (не обязательно)
* description - описание, можно использовать html (не обязательно)

## Vector layer
Создание векторного слоя включает в себя 3 этапа:

1. Подготовка векторных данных для слоя
2. Загрузка векторных данных
3. Создание слоя

### Подготовка векторных данных для слоя
При подготовке векторных данных необходимо преобразовать их к формату ESRI Shape, при этом поле с именем ID является запрещенным. Кроме того, файл должен иметь валидную систему координат и кодировку UTF-8 или CP1251.
Также геометрии должны быть валидными и иметься у всех записей, атрибуты не должны содержать непечатных символов.

### Загрузка векторных данных
Подготовленный шейп-файл необходимо заархивировать в zip и загрузить при помощи следующего запроса:
```
POST http://<ngw url>/file_upload/upload
```
Далее следует multipart post запрос. В запросе вводятся следующие имена параметров формы:
name = "имя файла"

В результате выполнения запроса должен быть получен ответ содержащий информацию о загруженном файле:
```json
{
  "upload_meta": [
    {
      "id": "0eddf759-86d3-4fe0-b0f1-869fe783d2ed", 
      "mime_type": "application/octet-stream", 
      "name": "ngw1_1.zip", 
      "size": 2299
    }
  ]
}
```

### Создание слоя
```json
POST http://<ngw url>/resource/0/child/

{
  "resource": {
    "cls": "vector_layer", 
    "description": null, 
    "display_name": "ggg www", 
    "keyname": null, 
    "parent": {
      "id": 0
    }
  }, 
  "vector_layer": {
    "source": {
      "encoding": "utf-8", 
      "id": "2f906bf9-0947-45aa-b271-c711fef1d2fd", 
      "mime_type": "application/zip", 
      "name": "ngw1_1.zip", 
      "size": 2299
    }, 
    "srs": {
      "id": 3857
    }
  }
}
```

где в POST запросе передается JSON следующего состава:
* cls - тип (для векторного слоя должен быть "vector_layer")
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/0 - {"id":0})
* display_name - имя набора
* keyname - ключ (не обязательно)
* description - описание, можно использовать html (не обязательно)
* vector_layer:srs - система координат в которую необходимо перепроецировать входной файл. Должна соответсвоваться СК веб карты
* vector_layer:source - характеристики загруженного файла

## Raster layer
Создание растрового слоя включает в себя 3 этапа:

1. Подготовка растра для слоя
2. Загрузка растра
3. Создание слоя

### Подготовка растра для слоя
В качестве растра должен выступать файл в формате GeoTIFF с 3-мя (RGB) или 4-мя (RGBA) каналами. Растр должен содержать географическую привязку, из которой возможно перепроецировать в СК веб-карты. Для каналов должны быть корректно заданы значения color interpretation. Рекомендуется использовать сжатие без искажения (LZW, DEFLATE) для снижения трафика при загрузки на сервер. Значение пиксела должно быть 1 байт (яркость от от 0 до 255).

## File bucket
Создание набора файлов включает в себя 2 этапа:

1. Загрузка файлов
2. Вызов POST запроса создание набора файлов

### Загрузка файлов:
```
POST http://<ngw url>/file_upload/upload
```
Далее следует multipart post запрос. В запросе вводятся следующие имена параметров формы:
name = "files[]"
filename = "имя файла"

В результате должен быть получен ответ о загрузке следующего вида:
```json
{
  "upload_meta": [
    {
      "id": "b5c02d94-e1d7-40cf-b9c7-79bc9cca429d", 
      "mime_type": "application/octet-stream", 
      "name": "grunt_area_2_multipolygon.cpg", 
      "size": 5
    }, 
    {
      "id": "d8457f14-39cb-4f9d-bb00-452a381fa62e", 
      "mime_type": "application/x-dbf", 
      "name": "grunt_area_2_multipolygon.dbf", 
      "size": 36607
    }, 
    {
      "id": "1b0754f8-079d-4675-9367-36531da247e1", 
      "mime_type": "application/octet-stream", 
      "name": "grunt_area_2_multipolygon.prj", 
      "size": 138
    }, 
    {
      "id": "a34b5ab3-f3a5-4a60-835d-318e601d34df", 
      "mime_type": "application/x-esri-shape", 
      "name": "grunt_area_2_multipolygon.shp", 
      "size": 65132
    }, 
    {
      "id": "fb439bfa-1a63-4384-957d-ae57bb5eb67b", 
      "mime_type": "application/x-esri-shape", 
      "name": "grunt_area_2_multipolygon.shx", 
      "size": 1324
    }
  ]
}
```

### Создание набора файлов:
```json
POST http://<ngw url>/resource/0/child/

{
  "file_bucket": {
    "files": [
      {
        "id": "b5c02d94-e1d7-40cf-b9c7-79bc9cca429d", 
        "mime_type": "application/octet-stream", 
        "name": "grunt_area_2_multipolygon.cpg", 
        "size": 5
      }, 
      {
        "id": "d8457f14-39cb-4f9d-bb00-452a381fa62e", 
        "mime_type": "application/x-dbf", 
        "name": "grunt_area_2_multipolygon.dbf", 
        "size": 36607
      }, 
      {
        "id": "1b0754f8-079d-4675-9367-36531da247e1", 
        "mime_type": "application/octet-stream", 
        "name": "grunt_area_2_multipolygon.prj", 
        "size": 138
      }, 
      {
        "id": "a34b5ab3-f3a5-4a60-835d-318e601d34df", 
        "mime_type": "application/x-esri-shape", 
        "name": "grunt_area_2_multipolygon.shp", 
        "size": 65132
      }, 
      {
        "id": "fb439bfa-1a63-4384-957d-ae57bb5eb67b", 
        "mime_type": "application/x-esri-shape", 
        "name": "grunt_area_2_multipolygon.shx", 
        "size": 1324
      }
    ]
  }, 
  "resource": {
    "cls": "file_bucket", 
    "description": null, 
    "display_name": "grunt_area", 
    "keyname": null, 
    "parent": {
      "id": 0
    }
  }
}
```

где в POST запросе передается JSON следующего состава:
* cls - тип (для набора файлов должен быть "file_bucket")
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/0 - {"id":0})
* display_name - имя набора
* keyname - ключ (не обязательно)
* description - описание, можно использовать html (не обязательно)
* file_bucket:files - перечень файлов входящих в набор (то что приходи в ответе при загрузке, files == upload_meta) 

## Vector (mapserver) style

## Raster style


TODO:

# Delete resource

GUI url: http://testing.gis.to/resource/RESOURCE_NUM/delete

```
DELETE http://<ngw url>/resource/0/child/4
```
где 
* 0 - идентификатор родительского ресурса
* 4 - идентификатор ресурса который необходимо удалить

# Rename resource

GUI url: http://testing.gis.to/resource/RESOURCE_NUM/update

```json
PUT http://<ngw url>/resource/7/child/8

{"resource":
  {"display_name":"test3",
   "keyname":"qw4",
   "parent":{"id":7},
   "permissions":[],
   "description":"rrr5"}
}
```
где 
* 7 - идентификатор родительского ресурса
* 8 - идентификатор ресурса который необходимо изменить

где в PUT запросе передается JSON следующего состава:
* parent - идентификатор родительского ресурса (должен совпадать с идентификатором в адресе запроса: resource/7 - {"id":7})
* display_name - новое имя группы
* keyname - новый ключ
* description - новое описание, можно использовать html
* permissions - новые настройки доступа

# Change resource permissions

Выполнятеся по аналогии с изменением ресурса. Обязательно необходимо передать настройки доступа.

TODO:

# Get resource data
У ресурсов можно получать их данные. Для векторных ресурсов это данные в формате GeoJSON, для растровых - TMS.

Для получения данных в формате GeoJSON необходимо выполнить следующий запрос:
```json
GET http://<ngw url>/resource/55/geojson/
```
,где 
* 55 - идентификатор ресурса векторного слоя.

Для получения данных в формате TMS необходимо выполнить следующий запрос:
```json
GET http://<ngw url>/resource/234/tms?z=7&x=84&y=42
```
,где 
* 234 - идентификатор ресурса растра;
* z=7 - уровень зума
* x=84 - номер тайла по вертикали
* y=42 - номер тайла по горизонтали

# Error reporting
Если в результате запроса была получена ошибка, то код ошибки передается в HTTP коде, а текст в виде Json в теле ответа.

```
HTTP/1.1 403 Forbidden
Server: nginx/1.4.6 (Ubuntu)
Date: Sun, 21 Sep 2014 00:05:31 GMT
Content-Type: application/json; charset=UTF-8
Content-Length: 44
Connection: keep-alive

{"message": "Attribute 'keyname' forbidden"}
```
# Identification by polygon

Полигон - потому что в настройках задается допуск в пикселях.

```json
POST http://<ngw url>/feature_layer/identify

{"srs":3857,
 "geom":"POLYGON((4188625.8318882 7511123.3382522,4188683.1596594 7511123.3382522,4188683.1596594 7511180.6660234,4188625.8318882 7511180.6660234,4188625.8318882 7511123.3382522))",
 "layers":[2,5]
}
```

Ответ:

```json
{
  "2": {
    "featureCount": 1, 
    "features": [
      {
        "fields": {
          "Id": 25, 
          "name": "\u0426\u0435\u0440\u043a\u043e\u0432\u044c \u0412\u0432\u0435\u0434\u0435\u043d\u0438\u044f \u041f\u0440\u0435\u0441\u0432\u044f\u0442\u043e\u0439 \u0411\u043e\u0433\u043e\u0440\u043e\u0434\u0438\u0446\u044b \u0432\u043e \u0425\u0440\u0430\u043c \u043d\u0430 \u0411\u043e\u043b\u044c\u0448\u043e\u0439 \u041b\u0443\u0431\u044f\u043d\u043a\u0435, 1514-1925"
        }, 
        "id": 3, 
        "label": "#3", 
        "layerId": 2
      }
    ]
  }, 
  "5": {
    "featureCount": 0, 
    "features": []
  }, 
  "featureCount": 1
}
```

# Get feature

```
http://<ngw url>/api/resource/{id}/feature/{fid} - один объект
http://<ngw url>/api/resource/{id}/feature/      - все объекты векторного слоя
```
Запрос: 

```json
http://demo.nextgis.ru/ngw/api/resource/1878/feature/8
```

Ответ:

```json
{
    "id": 8,
    "geom": "MULTIPOLYGON (((4071007.5456240694038570 7385427.4912760490551591, 4071010.5846461649052799 7385440.8649944914504886, 4071018.6441773008555174 7385439.0351102603599429, 4071019.4902054299600422 7385442.7727465946227312, 4071057.3388322992250323 7385434.1683989763259888, 4071056.4928041673265398 7385430.4307667789980769, 4071065.5208148718811572 7385428.1726148622110486, 4071062.6153761623427272 7385414.7794514624401927, 4071058.2961799190379679 7385415.5581231201067567, 4071055.1347063803113997 7385401.6588457319885492, 4071007.8795825401321054 7385412.3850365970283747, 4071011.1301116724498570 7385426.6931363716721535, 4071007.5456240694038570 7385427.4912760490551591)))",
    "fields": {
        "OSM_ID": 128383475,
        "BUILDING": "apartments",
        "A_STRT": "проспект Ленина",
        "A_SBRB": "",
        "A_HSNMBR": "209",
        "B_LEVELS": "14",
        "NAME": ""
    }
}
```
