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
We use the `<measure>` element and `@commodity` attribute to indicate specific commodities bought and sold. Most lines contain a commodity unless the line is an indication of labor or service provided. In the above examples, we have marked for the barn frame in the second `<item>`, but in the previous `<item>` framing and covering are forms of labor that we are, as of yet, wrapping in a child element of `<item>`. When a commodity's unit is not a defined measurable unit we use the value "whole" to indicate a whole "whatever the commodity attribute indicates". 
Most of the lines also have a cost/price listed to the right of the commodity/service. We have developed a notation system which lists this cost/price as a standardized pound-shilling-pence unit value (£sd) in a six digit sequence (seen in the above `@quantity` attributes of the `<measure type="currency">` elements). This method makes for easy retrieval of the values when we process this information later. **Note:** Some characters are reserved in XML; you can see an example of this in the first item (& = &amp;).

***
  
````
<item>
   <g ref="#stItem"/>
   <measure commodity="flaxseed" quantity="6.5" unit="whole">6 1/2 of flax</measure>
   <g ref="#longHyphen" n="4"/> at 
   <measure type="currency" unit="£sd" quantity="010000">1</measure>
</item>
<item>
   <g ref="#stItem"/>
   <measure commodity="flaxseed" quantity="6.75" unit="whole">6 3/4 
   <g ref="#ditto"/><add resp="#RF">of flax</add></measure>
</item>
````
The above line items provide examples of how some of the special characters fall in relation to the other text seen in a line. Please refer to the [special character codebook page](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/wiki/Special-Characters) for a greater explanation of the `<g>` elements seen above. 

***
````
<item>
   <persName ref="#CaptAllen">Capt allen</persName> 
   <g ref="#longHyphen" n="3"/> 5 1/4 paid
</item>
<item>
   <persName ref="#DavidBradley">David Bradley</persName> 
   <g ref="#longHyphen" n="2"/> 19 paid
</item>
<item>
   <persName ref="#BradleyBulkley">Bradley Bulkley</persName> 
   <g ref="#longHyphen" n="1"/> 18 paid
</item>
````
For lines that we have yet to determine a clear meaning behind we are transcribing the text and marking up the portions of the text that are clearly indications of something identifiable (i.e. people's names).