**Citations**
When there is an editor of a volume, add their name following the title before the publisher info.
- For example: In *Music for piano. II,* edited by Sylvia Glickman. Bryn Mawr, Pa.: Hildegard Pub., 1997.
- View this [example](https://github.com/annakijas1/rebalancing-music-canon/blob/main/_texts/beach-op015_no1_in_autumn.md)

**Hyperlinking**
When hyperlinking in a md file include target="_blank" in the link so the page will open in a new window.
- For example: `<a href="http://ks4.imslp.info/files/imglnks/usimg/d/d5/IMSLP364818-PMLP23855-Carreno_-_Gottschalck_Waltz.pdf" target="_blank">IMSLP.org</a>`

**Removing a final or double barline at the end of an incipit**
- Open the MEI XML file and check if there is a double barline at the end
- You will see a line that includes the word "end": 

               `<measure xml:id="measure-0000001354129631" right="end" n="6">`

- The "end" should be changed to "single":

                  `<measure xml:id="measure-0000001354129631" right="single" n="6">`


**Hiding the time signature**
- If an incipit does not require a time signature open the MEI file and find the line (or lines if multiple staves) that start contain the meter.count and meter.unit

               `<scoreDef key.sig="3f" meter.count="4" meter.sym="common" meter.unit="4"/>`

-Delete the line (or lines) from the MEI file and the time signature will no longer appear at the beginning of your incipit