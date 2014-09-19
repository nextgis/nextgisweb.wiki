NGW sandbox instance - try whatever you like: http://testing.gis.to

# Create resource

## Group

GUI url: http://testing.gis.to/resource/0/create?cls=resource_group

```
POST /resource/0/child/

{"resource":
  {"cls":"resource_group",
   "parent":{"id":0},
   "display_name":"test",
   "keyname":"test_key",
   "description":"qqq"
  }
}
```

# Delete resource

GUI url: http://testing.gis.to/resource/<resource num>/delete

```
DELETE http://<ngw url>/resource/0/child/4
```
где 
* 0 - идентификатор родительского ресурса
* 4 - идентификатор ресурса который необходимо удалить

# Rename resource

GUI url: http://testing.gis.to/resource/<resource num>/update
