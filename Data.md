## Folder Content

### Manuscript Data

The DATA Folder contains the Manuscript XML after the necessary first transformation step. This XML is stored inside a dedicated folder, with the Manuscript Abbrevation as Foldername.

E.G. 

`Data > Pen540 > Pen540.xml`

`Data` <br/>
` |----{MS-Abbr}` <br/>
`      |------{MS-Abbr}.xml` <br/>


This way, all the variables in the DSD XSLT, which creates the index file for the Dörtl Snippet Detector, have the correct values. 
The Images are stored in our Shared File System in an IMG Folder in the Projectfolder. Here the images of a certain Manuscript are stored in a Folder with the same Manuscript Abbrevation Foldername (--> same DSD variables can be used). 

Data Repo Filestructure: 

`Data` <br/>
` |----{MS-Abbr}` <br/>
`      |------{MS-Abbr}.xml` <br/>
`      |------index.html`

Image Folder Filestructure:


`{SFS-PATH}` <br/>
` |----{Projectfolder}` <br/>
`      |------IMG` <br/>
`             |------{MS-Abbr}` <br/>
`                    |---------*.jpg`

### Glossit Data

The Repositoriy also contains a folder named lists, where all necessary lists (also for the frameworks) are stored. 