NGW sandbox instance - try whatever you like: http://testing.gis.to

# Create resource

## Group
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
```
DELETE http://<ngw url>/resource/0/child/4
```
где 
* 0 - идентификатор родительского ресурса
* 4 - идентификатор ресурса который необходимо удалить

# Rename resource
