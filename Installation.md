# Installation and Prerequisites

Before using `dataset_builder`, ensure the following prerequisites are met:

**Python**:

- Python 3.11+ is installed (the package uses dataclasses and type hints)
- For Python 3.8, 3.9 and 3.10, the package is known to work however there is currently no test that cover them.
- For Python 3.6 and 3.7, use the `0.0.5` pre-release, they are confirmed to work. However support for them has been dropped in favor of newer python library.

**Python libraries** - Installing this package means that you will be prompt to install the following packages: 

- `PyYAML` (for reading YAML config)
- `Requests` (for HTTP requests in web crawling)
- `tqdm` (for progress CLI feedback)
- `pandas` and `numpy` (for data manipulation in manifest and visualization)
- `matplotlib` and `matplotlib-venn` (for generating plots and Venn diagrams)

**Dataset structure**: 
- You should have a source dataset directory with images organized by taxonomic class and species. 
For example: `src_dataset/[Class]/[Species]/*images*.jpg`. The pipeline will uses these subfolder names to identify classes and species. Ensure this source directory exists and is populated with data.
- If you plan to create a new dataset (the "destination" dataset), decide on a path for it. The pipeline can create the folder and copy images into it.
Similarly, decide on an **output directory** for intermediate results (JSON files, plots, etc)

**Installing**: 
Install from PyPI:
```
pip install dataset_builder
```
Install from source:
```
git clone https://github.com/HoangPham6337/iNaturelist_dataset_builder
cd dataset_builder
pip install -e .
```
_(Make sure to install inside a virtual environment if desired)_

After installation, confirm you can import the package in Python:
```
import dataset_builder
```