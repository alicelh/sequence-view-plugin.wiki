# Project Description

Sequence View Plugin is a visualization plugin engine for SynBioHub to enhance the functional annotations of DNA sequence which are coordinated with the SBOL Visual standard. 

As a design repository for Synthetic Biology, SynBioHub enables genetic components and designs to be uploaded and shared. As such it facilitates the sharing and searching for information, combining data from a variety of sources. SynBioHub uses the Synthetic Biology Open Language (SBOL) an open-source data standard that enables an information-rich encoding of genetic information. 

To enable greater utility of the SynBioHub platform, it is necessary to extend its capability in a manner that will enhance its usability to genetic wet-lab workers, creating better synergy between the digital and physical workflows. When creating or using genetic designs in the laboratory, experimentalists frequently want to interrogate the information for specific DNA ‘parts’ prior to using them. The annotation of a DNA sequence will define which strings of the DNA nucleotide sequence encode specific functions. Being able to visualize the correlation of sequence to function is critical for experimentalists. Sequence View Plugin is such a visualization tool to enhance the usability of the platform and facilitate the integration of digital and physical workflows.

![Interface](https://github.com/alicelh/sequence-view-plugin/blob/master/images/interface.png)

# Goals

1. Integrate [SeqViz](​https://tools.latticeautomation.com/seqviz/​) into SynBioHub as a plugin. 
2. Show functional annotation for the sequence using visbol.
3. Add interaction between SBOL glyphs and sequence view to better explore the sequence. 

# Plugin Working Mechanism

![plugin working mechanism](https://github.com/alicelh/sequence-view-plugin/blob/master/images/plugin.png)

Visualization plugin is called when a part page is rendered. In Phase 1, the status of the plugin is checked to ensure it is ready to serve requests. Then the plugin evaluates its ability to run by comparing the data type received to the data types it can handle in Phase 2. Here the Sequence View Plugin can only handle the page having the data type of "Component". Finally, in Phase 3, SynBioHub will send metadata about the part and links to its SBOL to the plugin engine. The plugin can use this data to make a webpage visualizing the sequence of the part. The webpage is described using HTML, which the plugin sends to SynBioHub to be displayed. SynBioHub will asynchronously update the part page to contain the rendered HTML webpage.

More information about SynBioHub plugin can be found in this paper([Extending SynBioHub’s Functionality with Plugins](https://pubs.acs.org/doi/10.1021/acssynbio.0c00056))

# Technology

**Plugin Server**: Express.js

**Visualization Script**: React + Webpack + Babel

**SBOL Parsing**: [sboljs](https://github.com/SynBioDex/sboljs) + [sbolmeta](https://github.com/ICO2S/sbolmeta)

**Library for visualization**: [visbol-js](https://github.com/VisBOL/visbol-js/tree/visbol_redesign) + [SeqViz](https://github.com/Lattice-Automation/seqviz)

## Data Process and Rendering

![Data Process and Rendering](https://github.com/alicelh/sequence-view-plugin/blob/master/images/phase3.png)

In phase 3 of the plugin engine, the metadata including the SBOL file URL of the page part will be sent to the plugin as a post request body. The plugin server will fetch SBOL file content string according to SBOL file URL and parse it using sboljs to get props data for rendering sequence view plugin. The props data will be stored in `window.__INITIAL_DATA__` to pass to SynBioHub and used for rendering the plugin. The rendering script is seqviz.js which is packed into public folder. If errors happen in the file parsing process, the plugin server will return webpage to show error information. The relevant code is as follow:
```
app.post('/Run', async (req, res) => {
  let url = req.body.complete_sbol.toString();
  let top_level = req.body.top_level.toString();
  let hostAddr = req.get('host');
  try {
    // Get SBOL file content string
    const csv = await getFileData(url);
    // parse SBOL file to get data for sequence view rendering
    const { displayList, parts } = await filesToParts(csv, { topLevel: top_level });

    const propdata = {
      style: {
        height: 600,
        width: 1100
      },
      size: {
        width: 500,
        height: 600
      },
      displayList: displayList,
      parts: parts,
    }

    const theHtml = `<!doctype html>
                    <html>
                      <head><title>sequence view</title></head>
                      <body>
                        <div id="reactele"></div>
                        <script type="text/javascript">window.__INITIAL_DATA__ = ${serialize(propdata)}</script>
                        <script type="text/javascript" src="https://${hostAddr}/seqviz.js" charset="utf-8"></script>
                      </body>
                    </html>`;
    res.send(theHtml);
  } catch (err) {
    const theHtml = `<!doctype html>
                    <html>
                      <head><title>sequence view</title></head>
                      <body>
                        <div id="reactele">
                        Error when parsing this file to get sequence data!
                        </div>
                      </body>
                    </html>`;
    res.send(theHtml);
  }
})
```

The visualization can be split into two parts, VisBOL and SeqViz. They shared the same selection and events using React Context to implement the viewer interaction.

# File Structure
```
./sequence-view-plugin
├── config # Bundle the project
│   ├── webpack.build.js # bundle the visualization module to seqviz.js
│   └── ...
├── io # SBOL file parsing
├── public # Serving static file folder
├── server.js # Create Express Server
├── src # Code used for visualization rendering
│   ├── utils # Utils for common function 
│   ├── seqviz # Interface rendering code
│   │   ├── Circular # Plasmid Viewer
│   │   ├── Linear # Sequence Viewer
│   │   ├── Visbol # SBOL Visual Viewer
│   │   ├── handlers # Selection and events handlers
│   │   └── ...
│   └── app.js # Project entry point
└── start.js # Use babel to compile server.js code
```

# Function Description

- SBOL visual glyph display, sequence visualization, and interaction with each other.
- Support distinguishing the SequenceAnnotation with multiple ranges(The ranges of the same SequenceAnnotation will be rendered using the same color)
- Support the selection of single or multiple ranges and their sequence copy
- Support dragging on plasmid viewer or sequence viewer to create a selection
- Tooltip display when hovering on SBOL visual glyph and sequence annotation of sequence viewer
- Support page jumping when double click component's SBOL visual glyph

![highlight](https://github.com/alicelh/sequence-view-plugin/blob/master/images/highlight.png)

![selection2](https://github.com/alicelh/sequence-view-plugin/blob/master/images/selection2.png)

![selection](https://github.com/alicelh/sequence-view-plugin/blob/master/images/selection.png)

# Installation

Follow the instructions on the [GitHub README](https://github.com/SynBioHub/synbiohub#manual-installation) to install SynBioHub locally on your system and start the SynBioHub process. In the Admin module, configure the plugin as follows:

![configuration](https://github.com/alicelh/sequence-view-plugin/blob/master/images/configuration.png)

1. Clone the Sequence View Plugin repository `git clone https://github.com/alicelh/sequence-view-plugin.git`
2. Change to the  Sequence View Plugin directory `cd sequence-view-plugin`
3. Install all the dependencies `npm install`
4. Start the plugin server `npm run local`

# Publish

Releases are published automatically using GitHub Actions. There is an action which fires on release publication. It publishes an image to Docker Hub as synbiohub/plugin-visual-seqviz, which will be used in public SynBioHub. It should be noticed that docker use server.js to start the server. The only difference between server.js and localserver.js is on line 67 where the src uses http or https. SynBioHub can only send https request to get seqviz.js file, so in the released docker version, it use server.js, not localserver.js. Thus, what other code updates in localserver.js should also be reflected in server.js. 

# Future Work

1. The current plugin does not support SBOL files in which lack the whole sequence element description. This usually happens for some components which have multilayer ComponentDefinition. It needs more consideration to extract the whole sequence from this kind of SBOL file.

2. Support linear format display in plasmid viewer

3. Optimize the render process
