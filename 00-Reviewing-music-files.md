**MuseScore**
- Review each incipit in MuseScore
- Export the file as an uncompressed MusicXML file
- Name the file separating the last name and title with underscores, for example: anderson_in_memoriam_zach_walker
- The .musicxml will be appended automatically

**Verovio Editor**
- Upload the MusicXML file into [editor.verovio.org](https://editor.verovio.org) and review it against the MuseScore file
- Check that the title, composer name, and score elements render correctly
- Make sure that it uses the correct barline at the end of the incipit
- If minimal corrections are necessary, make a note of them and correct the file once you export it in MEI format
- Export the MEI file from Verovio or if you are logged into GitHub use the "Export (commit/push) to GitHub" function
- Name the file separating the last name and title with underscores, for example: anderson_in_memoriam_zach_walker.mei (include the .mei) and 
  add a brief note before committing to GitHub

**Adding Metadata**
- Open the mei file directly from GitHub in your Atom Editor and make any necessary corrections
- Make sure Atom tells you the file is well-formed and valid. If it is not, check for errors and correct them if you can
- Add/review the following metadata within the <respStmt> section:

            `<respStmt>
              
                <persName role="composer">composer's name</persName>

                <persName role="transcriber">insert name</persName>

                <persName role="reviewer">insert name</persName>

             </respStmt>`

- Add/review the following metadata within the <pubStmt> section:


         `<pubStmt>


             <publisher>Rebalancing the Music Canon</publisher>

         <!--The date is automatically generated when file is exported from MuseScore-->
             <date isodate="2021-05-07" type="encoding-date">2021-05-07</date>


             <availability>

                <useRestrict>The incipits are provided for educational use only and are not to be used commercially. Incipits are assigned a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.</useRestrict>

             </availability>

             <identifier>

             <ref target="https://rebalancing-music-canon.com/"/>

             </identifier>

          </pubStmt>`

**Update the tempo marking elements**
An un-edited MEI file will include tempo elements in separate lines, like this:

`<tempo xml:id="t9lcysj" place="above" staff="1" tstamp="1.000000" xml:lang="it" midi.bpm="120.000000" mm.unit="2">
   <rend xml:id="rxgtbqz" fontweight="bold">Presto </rend>
   <rend xml:id="rh7oju9" fontweight="bold">c. 92</rend>
   <rend xml:id="r1an7ji" fontname="VerovioText"></rend> = </tempo>`

For some reason when this is rendered using Verovio the space after "Presto" does not remain and numeral "c. 92" appears before the notehead.

In order to control how the tempo markings appear on the rendered HTML page you need to put all of the tempo elements into one single line and delete the original lines with that information. The above example would be edited like this:

`<tempo xml:id="t9lcysj" place="above" staff="1" tstamp="1.000000" xml:lang="it" midi.bpm="120.000000" mm.unit="2">
   <rend xml:id="r1an7ji" fontname="VerovioText"> Presto </rend> = c. 92</tempo>`
