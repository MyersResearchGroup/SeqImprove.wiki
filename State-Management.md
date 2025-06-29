# State Management
SeqImprove uses **Zustand** for state management with key stores:

```javascript
// Main store structure
{
  document: SBOL2GraphView,          // Parsed SBOL document
  sequenceAnnotations: Array,        // Sequence annotations
  textAnnotations: Array,            // Text annotations  
  synBioHubUrlPrefix: String,        // Current SynBioHub instance
  isLoggedInToSomeSynBioHub: Boolean // Authentication state
}
```