We are using a list/list-item system of markup. A new list is started for each new "margin" heading or larger "group" heading. A `<list>` element groups together all of the lines under any single heading. Each line sits inside of an `<item>` element. Below are several examples of "items" and explanations of the various "item" parts. 

***
  
````
<item>Joiners Bill Framing &amp; Covering Barn
   <measure type="currency" unit="£sd" quantity="091800">9 18 0</measure>
</item>
<item>
   <measure commodity="frame" unit="whole" quantity="1">Frame for Barn</measure>
   <g ref="#longHyphen" n="6"/>
   <measure type="currency" unit="£sd" quantity="030600">3 6 0</measure>
</item>
````
:arrow_right: We use the `<measure>` element and `@commodity` attribute to indicate specific items. Most items contain a commodity unless the item is an indication of labor or service provided. So in the second item we have marked for the barn frame, but in the previous item framing and covering are forms of labor that we have not decided on a means to markup (as of now). When a commodity's unit is not a defined measurable unit we use the value "whole" to indicate a whole "whatever the commodity attribute indicates". **Note:** Some characters are reserved in XML; you can see an example of this in the first item (& = &amp;).
