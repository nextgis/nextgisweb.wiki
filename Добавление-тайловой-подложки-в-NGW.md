Для добавления новой стандартной (SlippyMap) подложки на карту NGW необходимо:  

1. Скопировать файл с определениями базовый слоев из директории кодов NGW в отдельную директорию (например в директорию с настройками сервера):  
cp /home/ngw_admin/ngw/**nextgisweb/nextgisweb/webmap/basemaps.json**   /home/ngw_admin/ngw/basemaps.json

1. Отредактировать скопированный файл, добавив новую секцию в список:  
```
    {  
         "keyname": "sputnik", 
         "mid": "ngw/openlayers/layer/XYZ",  
         "url": "http://tiles.maps.sputnik.ru/tiles/kmt2/${z}/${x}/${y}.png",  
         "title": "Sputnik"  
    }  
```
заменить url на свой

1. Прописать скопированный слой в конфиге NGW config.ini:  
`
    basemaps = /home/ngw_admin/ngw/basemaps.json
`
1. Перезагрузить сервис NGW:  
`
supervisorctl -c ./supervisor/supervisor.conf restart all
`
