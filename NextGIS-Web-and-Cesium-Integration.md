Задачи
======

* Отображение слоёв NextGIS Web на глобусе Cesium
* Оценка возможности применения экструзии к слоям NextGIS Web


Текущая ситуация
================

* Последняя версия [ol-cesium](https://github.com/openlayers/ol-cesium) не совместима с версией [openlayers](https://github.com/openlayers/openlayers), используемой в NextGIS Web (4.6.4). Попытка перевести NextGIS Web на последнюю версию OpenLayers - задача не тривиальная, быстро решить не получится. Поэтому для тестов использовалась версия ol-cesium 1.35, совместимая с OpenLayers 4.6.4 (последние версии: ol-cesium - 2.4.0, openlayers - 5.2.0).
* ol-cesium не умеет работать со слоями типа Image в NextGIS Web (вообще со слоями, использующими `ImageLoadFunction` [PR541](https://github.com/openlayers/ol-cesium/pull/541)), для этого пришлось дорабатывать как NextGIS Web, так и ol-cesium. Внутри ol-cesium слои типа Image всё равно запрашиваются тайлами.
* Идентификация на глобусе не работает, нужно выяснять причины
* Экструзия "из коробки" в ol-cesium не поддерживается и требует дополнительной разработки (примеры обсуждения похожей задачи: [#360](https://github.com/openlayers/ol-cesium/issues/360), [#167](https://github.com/openlayers/ol-cesium/issues/167)).

Что сделано
===========

* Внесены изменения в NextGIS Web и в ol-cesium для корректной работы со слоями типа Image
* Выполнена сборка ol-cesium с соответствующими изменениями
* На карту NextGIS Web добавлена кнопка для перключения между 2D и 3D, сам Cesium загружается только при первом нажатии на эту кнопку
* Создан реалальный [пример](http://dev.nextgis.com/practice2/resource/1/display), демонстрирующий переключение между 2D и 3D
* Все изменения были только в JavaScript части, исходный код расположен в этой ветке [cesium](https://github.com/nextgis/nextgisweb/tree/cesium)