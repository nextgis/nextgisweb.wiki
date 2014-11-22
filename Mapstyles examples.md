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