# Key Components

## Frontend Structure (`apps/web/src/`)
```
components/
├── CurationForm.jsx         # Main curation interface
├── UploadForm.jsx           # File upload and initial setup
├── SequenceSection.jsx      # Sequence visualization & annotation
├── TextSection.jsx          # Text annotation interface  
├── SequenceHighlighter.jsx  # Visual sequence display
└── ...                      # Other UI components

modules/
├── store.js                 # Zustand state management
├── api.js                   # Backend API calls
├── sbol.js                  # SBOL document manipulation
└── util.js                  # Helper functions
```

## Backend Structure (`apps/server/`)
```
app.py                       # Main Flask application
assets/synbict/              # Feature libraries for annotation
├── feature-libraries/       # SBOL collections for part matching
requirements.txt             # Python dependencies
Dockerfile                   # Container configuration
```

## Backend

There are 8 API routes, the least obvious of which is

    @app.get("/api/boot")
    def boot_app():
        return "Rise and shine"

This endpoint gets queried as soon as someone visits the SeqImprove website. The purpose of this is to trigger the invocation of the `setup` function. Flask will call `setup()` when your API gets its first request. We use the `setup` function to load the feature libraries that SynBict uses for annotating DNA sequences, which is a time consuming operation.

When running SeqImprove locally, the `setup` function will run once and never again, or at least not until you restart the backend. But in a cloud computing environment, the backend server will shut down when it is not in use. So we ensure that `setup` runs as soon as someone visits the website so that annotating sequences will go much faster, as the user won't have to wait for the `setup` to finish, as it will have a head start.

The sequence annotations are taken care of by [SYNBICT](https://github.com/SD2E/SYNBICT), which internally uses the [flashtext](https://github.com/vi3k6i5/flashtext) python library for string matching.