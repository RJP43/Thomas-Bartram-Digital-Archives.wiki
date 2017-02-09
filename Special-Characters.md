Bartram frequently uses special characters and notations to indicate a variety of things. We have not determined exactly what each of these characters mean, as of yet, but we have decided to capture these characters in our XML. Below are images of the characters, our XML tag used to indicate the character(s) presence in the transcription, and an explanation of our understanding of the character's purpose and/or where the character is most frequently used.

***

![afterName special character](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/blob/master/specialCharacters/afterName.png)  
`<g ref="#afterName"/>`  :arrow_right:  Frequently comes after the name of a person when a person's name is used as a "group" heading. We speculate it is a signature, but we are uncertain whose signature it would be if it even is one. 

  
    
![currency special character](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/blob/master/specialCharacters/currency.png)  
`<g ref="#currency"/>`  :arrow_right: Appears before money notation; most often seen when Bartram is totaling monetary values. The symbol bears resembelance to the pound symbol (£). 
  
  
  
![ditto special character](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/blob/master/specialCharacters/ditto.png)  
`<g ref="#ditto"/>`  :arrow_right: Used to indicate "same as above" (ditto). **Note:** When we see this symbol, we add some additional markup to indicate the text "from above" that is meant to be repeated by the symbol. For example:  
`<g ref="#ditto"/><add resp="#RF">Shop</add>` _(the resp attribute points to the id of the encoder)_  
  
  
  
![longHyphen special character](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/blob/master/specialCharacters/longHyphen.png)  
`<g ref="#longHyphen"/>`  :arrow_right: Seen frequently at the end of a list item (series of hyphens) used in manuscript to indicate a connection between item and price/cost. **Note:** We have decided to include the number of hyphens in an n attribute so when we transform this document into presentation markup (HTML) we can replicate the manuscript. For example:  
`<g ref="#longHyphen" n="6"/>`    
   
  
  
![stItem special character](https://github.com/RJP43/Thomas-Bartram-Digital-Archives/blob/master/specialCharacters/startItem.png)  
`<g ref="#stItem"/>`  :arrow_right: Seen frequently at the start of a list item, it looks similar to the word "To" or the percentage symbol (%). We speculate this was Bartram's way of indicating a new item in his log. 
