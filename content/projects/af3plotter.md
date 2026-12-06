---
title: "af3plotter"
lang: "PYTHON 3.9+"
license: "MIT LICENSE"
summary: "Command-line tools that turn AlphaFold 3 and AlphaFold Server result folders into confidence plots and a single PDF report."
repo: "https://github.com/paulynamagana/af3plotter"
featured: true
kind: "TOOL"
order: 2
features:
  - "Combined pLDDT, PAE and contact-probability plots for every predicted model."
  - "Per-chain ipTM and pTM box plots and summary heatmaps across all seeds and samples."
  - "af3-create-report collects everything into one PDF; af3-run-all runs the whole pipeline in one step."
  - "Grew out of af3_report, a Google Colab notebook and set of scripts for the zip files AlphaFold Server returns."
---
AlphaFold Server returns a zip file of JSON confidence metrics for each job, and reading through them by hand quickly gets tedious once you run more than a few predictions. af3plotter batch-processes a results folder and produces the standard confidence plots, so you can judge prediction quality and inter-chain interfaces at a glance.

It started as [af3_report](https://github.com/paulynamagana/af3_report), a Colab notebook with standalone plotting scripts, and was then packaged as an installable tool with console commands and tests.
