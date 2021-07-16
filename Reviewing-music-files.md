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
