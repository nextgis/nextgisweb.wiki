Эти заметки должны постепенно переноситься в документацию, issues и т.п. места

#### Права на просмотр

В качестве группы "Пользователи" нужно использовать системного пользователя "Прошедний проверку". При проверке прав этот пользователь соответствует любому пользователю, прошедшему аутентификацию.

## Ошибки и предупреждения

Несущественное предупреждение:

     ault.py:471: SAWarning: Unicode type received non-unicode bind param value.
     processors[key](compiled_params[key])
 
### Фичи

На данный момент при добавлении двух слоёв с одинаковым названием возникает ошибка.

При добавлении слоя из PostGIS сейчас нужно указать проекцию EPSG:3857

При миграции рекомендуется копировать тематические данные из баз PostGIS следующим образом:
1. В девелоперской сборке программы NextGIS Manager перетащить через drag-and-drop по одной схеме между базами.
2. В PgAdmin выставить для скопированых схем права на чтение для public (или для пользователя БД под которым обращается NextGISWeb) 
 

Импорт картостилей из qml с условиями сейчас работает некорректно. После импорта нужно немного изменить стиль вручную. Так же устарела инструкция.
Непустое условие в картостиле пишется так:  <expression>"птицы"</expression>
Пустое условие в картостиле пишется так: <expression>''</expression>

Пример работающего картостиля с условиями:
```
<map>
  <layer>
    <classitem>Group</classitem>
    <class>
      <expression>''</expression>
      <style>
        <width>10.9417322835</width>
        <color red="179" green="146" blue="251"/>
        <linecap>square</linecap>
        <linejoin>bevel</linejoin>
        <!-- Остались необработанные атрибуты: offset_unit, draw_inside_polygon, width_unit, customdash_unit, customdash_map_unit_scale, offset_map_unit_scale, width_map_unit_scale -->
      </style>
    </class>
    <class>
      <expression>"млекопитающие"</expression>
      <style>
        <width>10.9417322835</width>
        <color red="82" green="193" blue="119"/>
        <linecap>square</linecap>
        <linejoin>bevel</linejoin>
        <!-- Остались необработанные атрибуты: offset_unit, draw_inside_polygon, width_unit, customdash_unit, customdash_map_unit_scale, offset_map_unit_scale, width_map_unit_scale -->
      </style>
    </class>
    <class>
      <expression>"насекомые"</expression>
      <style>
        <width>10.9417322835</width>
        <color red="139" green="75" blue="64"/>
        <linecap>square</linecap>
        <linejoin>bevel</linejoin>
        <!-- Остались необработанные атрибуты: offset_unit, draw_inside_polygon, width_unit, customdash_unit, customdash_map_unit_scale, offset_map_unit_scale, width_map_unit_scale -->
      </style>
    </class>
    <class>
      <expression>"птицы"</expression>
      <style>
        <width>10.9417322835</width>
        <color red="55" green="90" blue="205"/>
        <linecap>square</linecap>
        <linejoin>bevel</linejoin>
        <!-- Остались необработанные атрибуты: offset_unit, draw_inside_polygon, width_unit, customdash_unit, customdash_map_unit_scale, offset_map_unit_scale, width_map_unit_scale -->
      </style>
    </class>
  </layer>
</map>
```






### В случае ошибки

* sqlalchemy.exc.ProgrammingError: (ProgrammingError) permission denied for database zapoved_ore_ngw
  Пользователю не хватает прав в базе. Он должен быть владельцем базы, и таблиц, см. в начале инструкции

* KeyError: 'database.host'
  Опечатка в конфиге

* OSError: [Errno 13] Permission denied: '/home/trolleway/ngw_ore/data_storage/raster_layer/79'
  Выставите права на запись растров в data_storage используя sudo mc
  sudo chmod 755 -R ./data_storage