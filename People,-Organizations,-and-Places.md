# People - `<persName>`  
All of the people that are mentioned in the text get tagged with `<persName>` elements. Each `<persName>` element gets an `@ref` attribute value with a `#` reference indicator to the xml:id that each person should have in the "`<back>`" of the XML file. Below we provide and example of the `<persName>` element and the corresponding entry in the `<listPerson>` section of the "`<back>`" of the XML file.

`<persName ref="#UrierBuckley">Urier Buckley</persName>`

````
<person xml:id="UrierBuckley">
   <persName>
      <surname>Buckley</surname>
      <forename type="first">Urier</forename>
      <forename type="middle"/>
      <genName/><!--generational name component; ie. Jr or II-->
      <addName/><!-- alias-->
   </persName>
   <note resp="#RF">BIOGRAPHICAL INFORMATION FOUND ON THE PERSON</note>
</person>
````  
  
**Note:** Not all entries in the "`<back>`" are required to have all parts of the example entry above. We provided the most robust version for the purpose of this example, but we remove the unused elements for those entries where the information is not available.  
  
***

# Organizations - `<orgName>`  
All of the organization that are mentioned in the text get tagged with `<orgName>` elements. Each `<orgName>` element gets an `@ref` attribute value with a `#` reference indicator to the xml:id that each organization should have in the "`<back>`" of the XML file. Below we provide and example of the `<orgName>` element and the corresponding entry in the `<listOrg>` section of the "`<back>`" of the XML file.  
  
`<orgName ref="#DanGreShou_Brick">Daniel Gregory &amp; Shouland</orgName>`  
  
````
<org xml:id="DanGreShou_Brick">
   <orgName>Daniel Gregory &amp; Shouland</orgName>
   <desc resp="#RP">brick seller</desc>
</org>
````
  
***
  
# Places - `<placeName>`  
All of the places that are mentioned in the text get tagged with `<placeName>` elements. Each `<placeName>` element gets an `@ref` attribute value with a `#` reference indicator to the xml:id that each organization should have in the "`<back>`" of the XML file. Below we provide and example of the `<placeName>` element and the corresponding entry in the `<listPlace>` section of the "`<back>`" of the XML file.
  
`<placeName ref="#UniqueIDforPlace">PLACE</placeName>`  
  
````
<place xml:id="UniqueIDforPlace">
    <placeName/>
    <location>
       <geo><!-- white-space separated lat. and long. coordinates; ie. 51.969604 -2.893146 --></geo>
    </location>
</place>
`````