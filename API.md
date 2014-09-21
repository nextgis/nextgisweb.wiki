NGW sandbox instance - try whatever you like: http://testing.gis.to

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

# Create resource

## Group

GUI url: http://testing.gis.to/resource/0/create?cls=resource_group

```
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

```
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

Выполнятеся по аналогии с изменением ресурса. Обязательно необходимо передать настройки досутпа.

TODO:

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
