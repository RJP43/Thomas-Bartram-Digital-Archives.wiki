In our transcriptions, Bartram's spelling and punctuation are retained. Where Bartram's spelling and hyphenation of words deviates from the standard, in order to facilitate searching we are using the TEI elements `<choice>`, `<sic>`, and `<reg>` to encode both Bartram's spelling and the regular international standard of Oxford English spelling (following the first listed spelling in the Oxford English Dictionary).  
  
````
<item>
   <choice>
      <sic>Ballance</sic>
      <reg resp="#RF">Balance</reg>
   </choice> Books <date when="1804-01-09">January 9 1804</date>
   <g ref="#currency"/> <measure type="currency" unit="£sd" quantity="050309">5:3:6</measure>
</item>
````
  
Above we have provided an example of our "idiosyncratic spelling markup" along with the other text of a line. When supplying the regularized spelling of the word the encoder is required to include their ID in the `@resp` attribute of the `<reg>` element. Below is the "idiosyncratic spelling markup" by itself. 
  
`<choice><sic>Ballance</sic><reg resp="#RF">Balance</reg></choice>`
