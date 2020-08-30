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
./sequence-view-plugin
├── config # Webpack
│   ├── utils # Utils for common function 
│   ├── seqviz # Interface rendering code
│   │   ├── Circular # Plasmid Viewer
│   │   ├── Linear # Sequence Viewer
│   │   ├── Visbol # SBOL Visual Viewer
│   │   ├── handlers # Selection and events handlers
│   │   └── ...
│   └── app.js # Project entry point
├── io # SBOL file parsing
├── src # Code used for visualization rendering
│   ├── utils # Utils for common function 
│   ├── seqviz # Interface rendering code
│   │   ├── Circular # Plasmid Viewer
│   │   ├── Linear # Sequence Viewer
│   │   ├── Visbol # SBOL Visual Viewer
│   │   ├── handlers # Selection and events handlers
│   │   └── ...
│   └── app.js # Project entry point
├── index.ts # Program Entrance
├── makeServer.ts # Create Express Server
├── router.ts # Router Definition
├── types # TypeScript Definitions
│   ├── http.ts # TypeScript Definitions for HTTP Request
│   ├── swagger.ts # TypeScript Definitions for Swagger Specification
│   └── utils.ts # Minor TypeScript Definitions
└── utils.ts # Util Functions