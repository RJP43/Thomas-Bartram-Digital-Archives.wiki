Below is our basic superstructure of the typical account book page. Not all of the pages in Bartram's log are identical; therefore, there are portions of this basic structure at are removed on some pages. However, we are providing here the most common version of the **outer**, structural markup.

***
````
<div type="page" facs="IMAGE FILENAME (i.e. Bartram-Thomas_Vol-001_1801-1819_003.jpg)">
         <div type="group" subtype="SEE BELOW">
                    <head>Main heading spanning across page indicating the person/place/reason for
                        the group of logged items (i.e. Account of Materials for Building). A new
                        div @type="group" is started for each "grouping" heading.</head>
                    <list type="entry" subtype="SEE BELOW">
                        <head>Heading (usually a date) that appears in the page's left margin
                            associated with a group of line entries (i.e. <date when="1801-04-10">April 10 1801</date>).
                            A new list is started for each margin heading. Not every list has a heading in the                 
                            margin because some lists start immediately after the main "group" heading.</head>
                        <item>Each line of the account log that is not a heading (of either kind
                            described above) is put into an item element. PLEASE SEE OTHER CODEBOOK
                            RULES FOR ENCODING OF INTERIOR LINE ITEMS!</item>
                    </list>
          </div>
</div>
````
`@subtype` on `<div type="group">`  :arrow_right:  Most frequently pages on the right-side of the account book are credit and pages on the left-side are debit. For our purposes, we are only using the subtype attribute if the page has been verified as either a "credit" or "debit". We might add attribute values if we determine there are pages that are neither credit or debit pages.  

`@subtype` on `<list type="entry">` :arrow_right:  Occasionally Bartram will summarize a group of entries with a couple of words or more frequently with a sum of the costs/prices listed down the right side of the page; therefore, we have created this subtype to hold such list items.

**NOTE:** A new `<div type="group">` is started for each "grouping" heading (as in any heading that spans the entire page). A new list is started for each "margin" heading. Also, not every list has a heading in the margin because some lists start immediately after the main "group" heading.