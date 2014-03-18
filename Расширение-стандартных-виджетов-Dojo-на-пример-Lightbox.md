Довольно часто возникает ситуация, когда функционала стандартных виджетов Dojo бывает недостаточно и его требуется изменить или расширить. Рассмотрим процесс того, как это можно сделать на примере виджета *dojox.image.Lightbox*.

## Задача

Рассматриваемый виджет содержит три кнопки управления изображениями: *Назад*, *Вперёд* и *Закрыть*. Требуется добавить еще одну кнопку, по нажатию на которой будет открываться новая вкладка в браузере с оригинальным изображением.

## Общие подходы к расширению виджетов

Зачастую виджет состоит из нескольких частей:

* Модуль JavaScript
* Шаблон HTML
* Файл стилей CSS

В зависимости от того, какого плана модификация требуется от исходного виджета зависит дальнейшая последовательность шагов:

1. Если вам требуется всего лишь поменять внешнее оформление виджета, то можно создать CSS-файл, переопределить в нем необходимые стили и загрузить его после исходного CSS-файла виджета.

2. Если изменения затрагивают DOM, то можно, используя *dojo/_base/declare*, унаследоваться от исходного виджета и в параметре *templateString* указать новый отредактированный шаблон. Но в этом случае, если при обновлении Dojo обновится и шаблон исходного виджета, то на вашем экземпляре это никак не отразится, поэтому  если вы этого не хотите, то можно не трогать шаблон, а произвести необходимые манипуляции программно (добавить, скрыть узлы и т.д.), добавив необходимые операции в метод *buildRendering* виджета.

3. Ну и если требуется добавление нового функционала, то путем использования *dojo/_base/declare* создается новый виджет, указывается в качестве базового класса оригинальный виджет и добавляются необходимые свойства и методы.

## Расширение dojox.image.Lightbox

Для добавления необходимой функции к виджету *dojox.image.Lightbox* нам придется выполнить все эти три пункта.

1. Подготавливаем изображение для новой кнопки и создаём CSS-файл:

   ``` CSS
   .LightboxFullScreen { float:right; width:16px; height:16px; cursor:pointer; }
   .claro .LightboxFullScreen { background:url('images/fullscreen.png') no-repeat center center; }
   ```

2. Расширяем код исходного виджета: программно добавляем необходимые DOM-узлы и обработчики.

   ``` JavaScript
   define([
       "dojo/_base/declare",
       "dojo/on",
       "dojo/dom-construct",
       "dojo/_base/lang",
       "dojox/image/Lightbox"
   ], function(
       declare,
       on,
       domConstruct,
       lang,
       Lightbox
   ) {
       return declare(dojox.image.LightboxDialog, {
           startup: function() {
               on(this.fullScreenButtonNode, "click", lang.hitch(this, this._fullScreenImage));
               this.inherited(arguments);
           },

           _fullScreenImage: function() {
               window.open(this.imgNode.src);
           },

           buildRendering: function() {
               this.inherited(arguments);
               this.fullScreenButtonNode = domConstruct.create("div", {
                   "class": "dijitInline LightboxFullScreen"
               }, this.titleNode, 2);
           }
       });
   });
```

3. В модуле, где требуется Lightbox, подключаем CSS-стиль оригинального виджета, новый CSS-стиль и создаем экземпляр расширенного виджета. Полный вариант кода можно найти [тут](https://github.com/nextgis/nextgisweb/commit/22190619e105943f4c7317fc8f88d4a9ff10af61).

## Ссылки

1. [Dojo FAQ: Is there a way to extend a widget’s template (e.g. Dialog)?](https://www.sitepen.com/blog/2013/05/15/faq-edit-widget-template/)
2. [Extending Dojo dijits to create custom widgets](https://www.ibm.com/developerworks/websphere/techjournal/1209_weller/1209_weller.html)