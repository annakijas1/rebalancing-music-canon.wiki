# Create an Incipit Page
Each incipit will need to have its own file within the texts folder in the repository. 
* The filename should follow this general model: lastname-title.md, so for example: leon-momentum.md. 
* If a title has multiple words or includes a number or mvt it will look like this: lastname-title_title_number.md, so for example: kay-five_portraits_001.md. 

Use the information about the composition found in your spreadsheet and then look up the same edition in JumboSearch in order to confirm the citation details, including:
- full title
- editor (if provided)
- call number
- publisher
- publication date
- call number
- stacks location (e.g. Music Library Stacks; Music Library Oversize)
- permalink to the catalog record

Additional editions information
- If there is a digitized edition available in IMSLP, HathiTrust, etc., add the link below the citation as shown in the template below.

Proof read the incipit page and view it on the website to make sure there are no extra spaces, missing punctuation, or misspelled text.

# Template
Template files are located in the [repository in this folder](https://github.com/annakijas1/rebalancing-music-canon/tree/main/_templates)

At the top of each incipit page you need to include these five elements

---
    layout: mei
    title: Title of Composition
    author: Composer Last Name, First Name
    permalink: /last-name-short-title or opus/number/
    document: mei filename
---
Provide citation details about this composition based on the exact score used to create the incipit. 
- Start the citation with "In" and use an asterisk * around the title to italicize it.

Add a link to Primo, the stacks location, and call number 
- <a href="Primo link" target="_blank">Music Library Stacks M###</a>

If a digital edition is available link to it and identify website/name of site. 
- Type in: "Other editions available in <a href="external link" target="_blank">enter the name of the site here</a>"


If use use a static image file (.png) instead of an mei file you will need to use "post" for layout and swap "document" with image." As follows:

    layout: post
    image: filename.png

View an [example](https://github.com/annakijas1/rebalancing-music-canon/blob/main/_texts/beach-op015_no1_in_autumn.md) of an MEI incipit page

* The filename should follow this general model: lastname-title.md, so for example: leon-momentum.md. 
* If a title has multiple words or includes a number or mvt it will look like this: lastname-title_title_number.md, so for example: kay-five_portraits_001.md. 