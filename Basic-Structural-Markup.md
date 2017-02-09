Below is our basic superstructure of the typical account book page. Not all of the pages in Bartram's log are identical; therefore, there are portions of this basic structure at are removed on some pages. However, we are providing here the most common version of the **outer**, structural markup.

***
````
<div type="page" facs="IMAGE FILENAME (i.e. Bartram-Thomas_Vol-001_1801-1819_003.jpg)">
         <div type="group">
                    <head>Main heading spanning across page indicating the person/place/reason for
                        the group of logged items (i.e. Account of Materials for Building). A new
                        div @type="group" is started for each "grouping" heading. </head>
                    <list type="entry">
                        <head>Heading (usually a date) that appears in the page's left margin
                            associated with a group of line entries (i.e. <date when="1801-04-10"
                                >April 10 1801</date>). A new list is started for each margin
                            heading.</head>
                        <item>Each line of the account log that is not a heading (of either kind
                            described above) is put into an item element. PLEASE SEE OTHER CODEBOOK
                            RULES FOR ENCODING OF INTERIOR LINE ITEMS!</item>
                    </list>
          </div>
</div>
````
