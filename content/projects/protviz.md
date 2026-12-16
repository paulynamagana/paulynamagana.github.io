---
title: "Protviz"
lang: "PYTHON 3.9+"
license: "MIT LICENSE"
summary: "A Python package that pulls protein annotations from PDBe, InterPro, TED and AlphaFold DB and draws them as aligned tracks along a single sequence axis."
repo: "https://github.com/paulynamagana/protviz"
featured: true
kind: "TOOL"
order: 1
features:
  - "One command, protviz P04637, fetches annotations by UniProt accession and writes a publication-ready figure."
  - "Built-in tracks for experimental structure coverage, ligand-binding sites, TED and CATH domains, Pfam families, AlphaFold pLDDT and AlphaMissense pathogenicity."
  - "Zoom to a residue range, expand overlapping entries into per-entry rows, or add your own annotations with CustomTrack."
  - "Usable from the command line, a Streamlit web app, or directly as a Python API."
---
Building a single view of what is known about a protein usually means querying several resources in turn, reconciling their coordinate conventions, and writing one-off plotting code. Protviz puts all of that behind one interface.

The design follows **Gviz** from R/Bioconductor: each annotation type is a *track*, tracks share a common coordinate system, and a figure is an ordered list of tracks. Data retrieval is kept separate from rendering, so unpublished or in-house annotations sit on the same sequence axis as the reference data.
