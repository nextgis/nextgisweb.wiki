##Unique symbols for polygons

```XML
<map>
  <layer>
    <classitem>rayon</classitem>
    <class>
      <expression>''</expression> <!-- Default case-->
      <style>
        <width>10.9417322835</width>
        <color red="179" green="146" blue="251"/>
        <linecap>square</linecap>
        <linejoin>bevel</linejoin>
      </style>
    </class>

    <class>
      <expression>"Агрызский"</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color red="80" green="24" blue="212"/>
      </style>
    </class>
    <class>
      <expression>"Азнакаевский"</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color red="73" green="210" blue="151"/>
      </style>
    </class>
    ...
    ...
  </layer>
</map>
```

[Preview](http://demo.nextgis.ru/ngw/resource/784/display?base=google-roadmap&bbox=5635903.5079496,7379720.8605349,5781745.3578974,7510275.3048279&styles=783), [source](http://demo.nextgis.ru/ngw/resource/783/update)

![](http://m-d.me/img/ss/20141122-40g-83kb.jpg)

##Graduated symbols for polygons (N classes)

```XML
<map>
  <layer>
    <class>
      <expression>('[VALUE]' ='')</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color blue="125" green="125" red="125"/>
      </style>
    </class>
    <class>
      <expression>([VALUE] le 30)</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color blue="0" green="0" red="255"/>
      </style>
    </class>
    <class>
      <expression>([VALUE] gt 30 and [VALUE] le 60)</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color blue="0" green="255" red="255"/>
      </style>
    </class>
    <class>
      <expression>([VALUE] gt 60)</expression>
      <style>
        <width>0.737007874016</width>
        <outlinecolor red="0" green="0" blue="0"/>
        <color blue="0" green="255" red="0"/>
      </style>
    </class>
  </layer>
</map>
```

[Preview](http://demo.nextgis.ru/ngw/resource/784/display?base=google-roadmap&bbox=5635903.5079496,7379720.8605349,5781745.3578974,7510275.3048279&styles=781), [source](http://demo.nextgis.ru/ngw/resource/781/update)

![](http://m-d.me/img/ss/20141122-o0i-86kb.jpg)



## OSM settlement_point

```XML
<map>
  <layer>
    <labelitem>name</labelitem>
    <class>
      <style>
        <color red="255" green="0" blue="0"/>
        <outlinecolor red="0" green="0" blue="0"/>
        <size>14.1732283465</size>
        <symbol>std:star</symbol>
        <!-- Остались необработанные атрибуты: outline_width, offset_unit, outline_width_unit, size_unit -->
      </style>
      <label>
        <type>truetype</type>
        <font>regular</font>
        <size>8.25</size>
        <color blue="0" green="0" red="0"/>
        <outlinewidth>3</outlinewidth>
        <outlinecolor blue="255" green="255" red="255"/>
        <position>ur</position>
      </label>
    </class>
  </layer>
</map>
```

## OSM railway line

```XML
<map>
  <layer>
    <classitem>Railway</classitem>
    <labelitem>name</labelitem>

    <class>
      <expression>disused</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class>  

    <class>
      <expression>monorail</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>narrow_gauge</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>preserved</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>rail</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>siding</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>spur</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>subway</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>construction</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 

    <class>
      <expression>tram</expression>
      <style>
        <color red="0" green="0" blue="0"/>
        <linejoin>round</linejoin>
        <width>1</width>
        <linecap>round</linecap>
        <!-- Остались необработанные атрибуты: width_unit, offset_unit, customdash_unit -->
      </style>
    </class> 
  </layer>
</map>
```

## OSM: Water polygons

```XML
<map>
  <layer>
    <labelitem>NAME</labelitem>
    <class>
      <style>
        <color red="102" green="153" blue="204"/>
        <outlinecolor red="102" green="153" blue="204"/>
      </style>
      <label>
        <type>truetype</type>
        <font>regular</font>
        <size>7</size>
        <color red="102" green="153" blue="204"/>
        <outlinewidth>2</outlinewidth>
        <outlinecolor red="255" green="255" blue="222"/>
        <!-- Ограничение подписи по масштабу -->
        <minscaledenom>1</minscaledenom>
        <maxscaledenom>100000</maxscaledenom>    
      </label>
    </class>
  </layer>
</map>
```