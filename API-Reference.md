# API Reference

## Core Endpoints
- `GET /api/boot` - Initialize server and load feature libraries
- `POST /api/annotateSequence` - Get sequence annotations using SYNBICT
- `POST /api/annotateText` - Get text annotations using BioBERT NLP
- `POST /api/convert/genbanktosbol2` - Convert GenBank to SBOL
- `POST /api/cleanSBOL` - Clean and normalize SBOL URIs
- `POST /api/findSimilarParts` - Find similar parts in databases
- `POST /api/importUserLibrary` - Import custom feature libraries from SynBioHub
- `POST /api/deleteUserLibrary` - Remove custom feature libraries

## Request/Response Examples
```javascript
// Sequence Annotation
POST /api/annotateSequence
{
  "completeSbolContent": "<sbol xml>",  
  "partLibraries": ["cello_library.xml"],
  "cleanDocument": true
}

// Text Annotation  
POST /api/annotateText
{
  "text": "This promoter regulates gene expression"
}
```