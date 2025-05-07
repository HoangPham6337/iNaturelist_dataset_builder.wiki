# Dataset Builder Package Guide

## Overview

`dataset_builder` is a Python package for automating species dataset preparation and visualization. It was designed with the iNaturalist dataset in mind (e.g. building regional subsets of iNaturalist data) but can be adapted to other datasets. The package provides a pipeline that can: extract and clean species data from various sources, cross-reference species between datasets, copy relevant files, generate train/validation splits (manifests), and produce visualizations like bar charts and cumulative distribution plots. An accompanying script `dataset_orchestrator.py` orchestrates all these steps in sequence, making it easy to run the entire pipeline with a single command.

**Key Features and Components**:
- **Web Crawling** Scrape species lists from web pages (e.g. iNaturalist checklists) and save to JSON (`json_web_crawl`)
- **Dataset Analysis** Scan a dataset directory (or JSON) to produce a species list and image count summary (`run_analyze_dataset`)
- **Cross-Referencing**: Identify overlapping species between two datasets (`run_cross_reference`)
- **File Copying**: Copy images of the matched species from a source dataset to a target dataset directory (`run_copy_matched_species`)
- **Manifest Generation**: Prepare a manifest of images with train/val splits, and identify dominant species (`run_manifest_generator`)
- **Visualization**: Create charts (species distribution bar charts and cumulative coverage plots) and Venn diagrams of species overlap (`run_visualization` and `venn_diagram`)
- **Configuration Management**: Load and validate pipeline configuration from YAML (`load_config`, `validate_config`)
- **Robust Error Handling**: Custom exceptions like `ConfigError`, `FailedOperation`, and `PipelineError` signal configuration issues or stage failures

This guide will walk through installation, configuration, usage of each component, and an end-to-end example using the orchestrator script.

[Installation](./Installation.md "Installation")
[Configuration](./Configuration.md "Configuration")
[Using the Orchestrator Script](./Pipeline.md "Using the Orchestrator Script")