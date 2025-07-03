# Architecture Overview
SeqImprove is a **monorepo** built with:
- **Frontend**: React + Vite + Zustand (state management) + Mantine UI
- **Backend**: Python Flask API with Docker containerization  
- **Build System**: Turborepo for monorepo management
- **Key Libraries**: SBOL2GraphView (SBOL parsing), SYNBICT (sequence annotation), text-ranger (text range manipulation), [BERN2](https://academic.oup.com/bioinformatics/article/38/20/4837/6687126) (NLP for text annotation)