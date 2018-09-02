Due to the age and nature of the text being transcribing, there are frequent instances where we are uncertain of what the text says. Below are several examples of how we markup unclear text. For each example, we provide how the markup looks in relation to the rest of the line's text, an explanation of the markup, and the snippet of unclear markup by itself.

**Every `<unclear>` element must have one `@reason` attribute, one `@unit` attribute, and one `@quantity` attribute.** 
   
> Possible Attributes for `@reason` :arrow_right: "strikethrough" or "illegible"    
> Possible Attributes for `@unit` :arrow_right: "chars" (for characters) or "words"  
  
**When making an attempt to guess what the text says the child `<supplied>` element must have an `@resp` attribute indicating the encoder's ID.**  

## Unclear Text with Best Guess Supplied
````
<item>
   <g ref="#stItem"/> Taning &amp; Curring 3 
   <unclear reason="illegible" unit="words" quantity="1">
      <supplied resp="#RF">Hides</supplied>
   </unclear>
   <measure type="currency" unit="£sd" quantity="000000">0</measure>
</item>
````
The above code indicates the text was difficult to make out, but the encoder made an educated guess at the text. Notice that when making a guess at the underlying text the `<unclear>` element is opened up and the guess is inserted in a child `<supplied>` element with the encoder's ID in the `@resp` attribute.  
  
`<unclear reason="illegible" unit="words" quantity="1"><supplied resp="#RF">Hides</supplied></unclear>`

## Unclear Text with More Than One Suggestion  
````
<unclear reason="illegible" unit="words" quantity="1">
<supplied cert="high" resp="#RF" n="1">pigs</supplied>
<supplied cert="medium" resp="#RF" n="2">figs</supplied>
<supplied cert="medium" resp="#RF" n="3">hogs</supplied>
</unclear>
````
Use this markup to indicate when there are more than one suggestion for the portion of unclear text. Notice there are now two `<supplied>` elements with in the `<unclear>`. The `@n` indicates the order of transcription, with 1 being the first transcribed suggestions and so forth. The '@cert' indicates the certainty of the suggestion. with high being most sure and low being least sure. The `<supplied>` with the highest `@cert` should have more than one editor's initials in the `@resp` attribute to indicate the certainty has been proofed by more than one person.  
  
## Text Crossed Out with Best Guess Supplied
````
<item>
   <persName ref="#DavidJudson">David Judson</persName>
   <g ref="#longHyphen" n="1"/> 18 <g ref="#longHyphen" n="1"/
   <unclear reason="strikethrough" unit="words" quantity="1">
      <supplied resp="#RF">No></supplied>
   </unclear> hay
</item>
````
In this instance, the text was crossed out but we were still able to make an educated guess at the underlying word. Notice that when making a guess at the underlying text the `<unclear>` element is opened up and the guess is inserted in a child `<supplied>` element with the encoder's ID in the `@resp` attribute.  
  
`<unclear reason="strikethrough" unit="words" quantity="1"><supplied resp="#RF">No</supplied></unclear>`

## Unclear Text with No Guess
````
<head>
   <date when="1801-10">
       <unclear quantity="1" unit="chars" reason="illegible"/> October 1801
   </date>
   <persName ref="#NathanielBurr">Nathaniel Burr</persName>
   <g ref="#afterName"/>
</head>
````
When the text is illegible and there is no best guess provided the `<unclear>` element is self-closing.  
  
`<unclear quantity="1" unit="chars" reason="illegible"/>`