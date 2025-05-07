# Using the Orchestrator Script

The easiest way to run the entire pipeline is to use `dataset_orchestrator.py`. This script ties together all the functions in sequence. Once your `config.yaml` is ready and the package is installed, you can run the orchestrator from the command line:

```bash
python dataset_orchestrator.py
```

_(Make sure your working directory is where the `config.yaml` and script are loaded, or adjust the script to point to the correct config path.)_

When run, the orchestrator will load and validate the config, then execute each stage of the pipeline in order. Each stage prints a banner and progress information to the console. If any stage fails or encounters an error, the script will halt and print an error message (including a stack trace for unexpected exceptions). Below, we detail each stage in the pipeline and the corresponding `dataset_builder` function used.

# Pipeline Stages and Function Usage

The pipeline consists of several stages. Here we describe each stage, how it is performed, and provide usage details for the underlying functions. You can also use these functions directly in a Python session or script if you need custom integration. For clarity, we'll follow an example scenario: using a source dataset (e.g., the iNaturelist 2017 dataset of training images) and creating a destination dataset for species in Haute-Garonne (a region in France) belonging to classes Aves and Insecta. This aligns with the example config above.

## 1. Web Crawling (Gather Species List from Web)
**Function**: 
```python
run_web_crawl(base_url, output_path, delay=1.0, total_pages=1, overwrite=False, verbose=True)
```

The pipeline begins by crawling a website to retrieve a list of species of interest. The run_web_crawl function uses HTTP requests to fetch a series of pages and parses species names from each page. It aggregates all species found, grouped by their class (e.g., "Aves", "Mammalia"), and saves the result as a JSON file.

**Inputs**:
- `base_url`: The URL prefix for the pages to scrape. This should include everything up to the page number. For example, in our scenario, base_url might be "https://www.inaturalist.org/check_lists/32961-Haute-Garonne-Check-List?page="
(which is an iNaturalist checklist for Haute-Garonne; page numbers will be appended to this URL).
- `output_path`: File path to save the scraped species data (JSON format). By convention, this file might be named after the region or target dataset (e.g., haute_garonne.json as in config).
- `delay`: Number of seconds to wait between page requests (to be polite to the server).
total_pages - How many pages to fetch in total.
- `overwrite`: If False and the output_path file already exists, the crawl is skipped to avoid re-downloading data.
- `verbose`: If True, prints details of the crawling progress (each page, etc.). Progress is also shown via a tqdm progress bar in the console.

**Operation**: 
The function checks if the output file exists and skipping is allowed. 
If not skipping, it validates the crawl parameters (ensuring `total_pages` > 0 and `delay` > 0 – otherwise raises `FailedOperation`).
Then it uses an internal scraper to fetch each page (using the base URL and page numbers 1 through `total_pages`), parse species names on each page, and accumulate them. A progress bar labeled "Scraping pages" will track the page fetching. 
After scraping all pages, it writes out a JSON file with all species grouped by class

**Output**:
A JSON file at `output_path`. The JSON structure is a dictionary where keys are class names and values are lists of species names. For example, after crawling, `haute_garonne.json` might look like:

```
{
  "Aves": ["Species A", "Species B", ...],
  "Insecta": ["Species X", "Species Y", ...],
  "Mammalia": [...],
  ...
}
```

It contains all classes found on the pages, but later we will filter to our `included_classes`. The function does not return a value (returns `None`), but writes the file and logs progress. If an unexpected error occurs during crawling (e.g. network failure), it raises `FailedOperation` with a message. 

**Example Usage**:
```python
from dataset_builder import run_web_crawl
run_web_crawl(
    base_url="https://www.inaturalist.org/check_lists/32961-Haute-Garonne-Check-List?page=",
    output_path="./output/haute_garonne.json",
    delay=1.0,
    total_pages=104,
    overwrite=False,
    verbose=True
)
```
This will crawl 104 pages of the specified checklist, saving species data into `./output/haute_garonne.json`. On subsequent runs, if the JSON exists and `overwrite` is still False, it will not crawl again (use `overwrite=True` to force refresh)

## 2. Dataset Analysis (Extract Species from Dataset)
**Function**:
```python
run_analyze_dataset(data_path, output_dir, prefix, target_classes, verbose=False, overwrite=False)
```

This stage analyzes a dataset to produce a species list and, if applicable, an image count summary. The same function is used for two slightly different scenarios:
- **(a)** Analyzing the freshly scraped species JSON (from Stage 1) to filter it to target classes.
- **(b)** Analyzing a dataset directory (e.g., the source dataset on disk) to list its species and images.

The behavior of `run_analyze_dataset()` adapts based on whether `data_path` is a JSON file or a directory:
- If given a JSON file (detected by file extension), it will read the JSON and filter its content to only include the specified `target_classes`.
- If given a directory path, it will scan the directory structure for class and species subfolders and count the images for each species.

In either case, results are written to JSON files in the `output_dir`, with filenames derived from the given `prefix`.

**Inputs**:
- `data_path`: Path to either a dataset folder or a species JSON file.
- `output_dir`: Directory where the output JSON files should be saved. It will be created if it doesn't exist.
- `prefix`: A short identifier for this dataset, used in output filenames. Typically you would use a dataset name (e.g., for source dataset path `.../train_val_images`, you might use prefix `train_val_images`; for the crawled Haute-Garonne data, prefix `haute_garonne`).
- `target_classes`: List of class names to include. Any species not belonging to these classes will be ignored.
- `verbose`: If True, print detailed info. In particular, for JSON input it will print a summary of how many species per class were found; for directory input it prints total species count.
- `overwrite`: If False (default), the function will skip processing if the expected output file already exists. Set to True to force re-analysis and overwrite existing JSON files.

**Operation (Directory mode)**:
The function scans the directory for class folders and species subfolders (filtered by target_classes). It counts how many species were found and prints the total. Then it counts the number of image files (JPEG) per species. Two JSON files are produced:
- A species list JSON: contains a dictionary of `{ class: [species list] }`.
- A composition JSON: contains a nested dictionary `{ class: { species: image_count, ... } }` giving the number of images for each species.
Both files are saved as `<prefix>_species.json` and `<prefix>_composition.json` in `output_dir`.

**Operation (JSON mode)**:
The function reads the existing JSON file (which should have a structure of classes -> species list) and filters out any classes not in `target_classes`. 
The filtered species dictionary is then saved as `<prefix>_species.json` in `output_dir`. In this mode, it does not produce an image count composition file (since the data came from web lists, not a local image set). The function will print a summary of the number of species per class if verbose is True (via an internal helper `_summarize_species_data`).

**Output**: Depending on mode:
- For a directory input, outputs `<prefix>_species.json` (species list) and `<prefix>_composition.json` (image counts by species) in the output directory. These JSONs are used in later stages.
- For a JSON input, outputs `<prefix>_species.json` (filtered species list). In our example, analyzing `haute_garonne.json` with prefix `haute_garnonne` and `target_classes = ["Aves", "Insecta"]` will create `haute_garonne_species.json` containing only birds and insects from the crawled data.
- The function returns `None` (its purpose it primarily to write files and possibly print info)

**Example Usage**:
1. Filter crawled data (JSON mode):
```python
# Assuming haute_garonne.json exists from web crawl
from dataset_builder import run_analyze_dataset
run_analyze_dataset(
    data_path="./output/haute_garonne.json",    # JSON from web crawl
    output_dir="./output",
    prefix="haute_garonne",
    target_classes=[run_cross_reference(output_file_path, json_1_path, json_2_path, data_1_name, data_2_name, target_classes, verbose=False, overwrite=False) -> Tuple[Dict[str, List[str]], int]"Aves", "Insecta"],         # filter only these classes
    verbose=True,
    overwrite=False
)
```
This will produce `./output/haute_garonne_species.json` containing only Aves and Insecta species from the crawled list.

2. Analyze source dataset (Directory mode):
```python
run_analyze_dataset(
    data_path="./data/train_val_images",   # source dataset root directory
    output_dir="./output",
    prefix="train_val_images",
    target_classes=["Aves", "Insecta"],    # only these classes are of interest
    verbose=True,
    overwrite=False
)
```
This scans the folder, counts `species/images`, and creates `train_val_images_species.json` and `train_val_images_composition.json` in `./output`. It might print output such as _"Total extracted species: 1234"_ and possibly a breakdown per class if verbose.

_In the orchestrator pipeline_: This function called multiple times. First, to process the web crawl JSON (as in example 1 above). Next, to analyze the source dataset directory. After copying files (later stage), it is called again to re-analyze the destination dataset directory now that it has been populated, and possibly to refresh the source dataset stats with all classes included. These repeated calls ensure up-to-date summaries for use in manifest generation and visualization.

## 3. Cross-Referencing Species Lists
**Function**:
```python
run_cross_reference(output_file_path, json_1_path, json_2_path, data_1_name, data_2_name, target_classes, verbose=False, overwrite=False) -> Tuple[Dict[str, List[str]], int]
```

After obtaining species lists for both datasets (source and target), the next step is to find the intersection of species between them. The `run_cross_reference` function takes two species-list JSON files and identifies which species (in the specified classes) appear in both datasets. This is crucial for determining which species to carry over from the source to the new dataset.

**Inputs**:
- `json_1_path` / `json_2_path`: File paths to the two JSON files containing species lists (as produced by `run_analyze_dataset`). In our example, one would be the source dataset species JSON (e.g. `train_val_images_species.json`) and the other is the crawled species JSON (e.g. `haute_garonne_species.json`)
- `output_file_path`: Path for the output JSON that will contain the matched species. A typical filename could be `matched_species_<sourceName>__<destName>.json`. For instance, `matched_species_train_val_images_haute_garonne.json`.
- `data_1_path` / `data_2_path`: Labels or names for the two datasets, just used for reporting or display. For example, `GlobalDataset` and `HauteGaronne`.
- `target_classes`: List of class names to consider for matching (should usually be the same `included_classes` from config). Only species in these classes will be checked and included in the overlap.
- `verbose`: If True, the function may print the total number of matched found.
- `overwrite`: If False, and the `output_file_path` already exists, the function will skip recomputation and simply load the existing file, returning its content. Set `overwrite=True` to force recalculation of the cross-reference.

**Operation**:
The function first checks if the output file already exists and should be reused. If not, it loads the two input JSON files (each expected to be a dict of classes to species lists). It verifies that both datasets have content; if one is empty or either file is not a valid JSON, it raises `FailedOperation`. Then it computes the set of species common to both, class by class:
- It iterate through each specified class in `target_classes`, and for that class, finds the intersection of species from `dataset1` and `dataset2`.
- It builds a dictionary of `{ class: [matched_species_list] }` for all classes where overlap exists.
- It also calculates the total number of matched species (summing across classes)

The matching logic is handled by a helper (internally `cross_reference_set`) which returns the matched species dict and a count.
Finally, the matched species dictionary is written to the specified `output_file_path` as JSON. The JSON will look similar to:
```python
{
  "Aves": ["Species A", "Species B", ...],
  "Insecta": ["Species X", "Species Y", ...]
}
```
containing only species found in both datasets, grouped by class.

**Output**:
A JSON file of matched species, and the function returns a tuple `(matched_species_dict, total_matches)`. The returned dictionary has the same structure (classes ->  list of species). The `total_matches` is an integer count of how many species in total were matched.

**Example Usage**:
```python
from dataset_builder import run_cross_reference
matches, count = run_cross_reference(
    output_file_path="./output/matched_species_train_val_images_haute_garonne.json",
    json_1_path="./output/train_val_images_species.json",
    json_2_path="./output/haute_garonne_species.json",
    data_1_name="GlobalDataset",
    data_2_name="HauteGaronne",
    target_classes=["Aves", "Insecta"],
    verbose=True,
    overwrite=False
)
print(f"Found {count} matching species.")
```
This will produce `matched_species_train_val_images_haute_garonne.json` listing species common to both the global and Haute-Garonne datasets. It will also output the total count if verbose (and we print it as shown). The returned `matches` dict can be used immediately for copying in the next stage.

_In the orchestrator_: This stage is labeled "Matching species between datasets". The script calls `run_cross_reference(...)` with the paths to the source species JSON, the crawled species JSON, and writes out the matched species JSON. If the file existed from a previous run, it will skip unless `overwrite` is true.

## 4. Copying Matched Species Files
**Function:**
```python
run_copy_matched_species(src_dataset, dst_dataset, matched_species_json, target_classes, overwrite=False, verbose=False)
```
Now that we know which species overlap, the pipeline copies those species images from the source dataset into the destination directory. The `run_copy_matched_species` function reads the matched species JSON and performs the file copying, creating the necessary folder folder structure for classes and species in the destination if not already present.

**Inputs**:
- `src_dataset` (str): Path to the source dataset directory (the root containing class folders). This is where images will be copied from.
- `dst_dataset` (str): Path to the destination dataset directory (root). This is where images will be copied to. (It should exist or be creatable, the function will ensure sub-directories exist)
- `matched_species_json` (str): Path to the JSON file containing matched species (output from stage 3)
- `target_classes` (List[str]): Teh list of classes to consider for copying. Typically the same `included_classes` (to filter which classes to copy from the matched list)
- `overwrite (bool, optional)`: In this context, `overwrite` controls error behavior for missing files. 
If `False` (default), the function will raise an error (`FailedOperation`) if any expected source species folder is missing images. If `True`, it will ignore missing species and proceed (use with caution, as missing data might lead to incomplete dataset).
This parameter does not overwrite existing files in the usual sense - copying is typically additive (it will skip files that already exist).
- `verbose` (bool, optional): If `True`, outputs detailed for each file or species being processed. If `False`, a progress bar will display the copying progress.

**Operation**:
The function first loads the matched species JSON into a dictionary. It validates the JSON structure to ensure it's a dict of lists (raises `FailedOperation` if not). It then filters the species dict to only the classes in `target_classes` and prepares a list of copy tasks:
- Each species in each class becomes a copy task (essentially an instruction to copy that species' folder). Internal helpers build these tasks (using `build_copy_tasks`) as objects that contain source and destination paths for each species folder.
- A progress bar (`tqdm`) is shown with a "Species" counter, indicating how many species have been processed out of the total. The total task = number of species in `matched_species` within the target classes.
- The function then calls `copy_all_species(tasks)` to perform the actual file copying for each task. This will copy image files from `src_dataset/[Class]/[Species]` to `dst_dataset/[Class]/[Species], creating directories as needed.
- The result of copying is three counts: `copied`, `skipped`, `missing`:
    - `copied`: how many species (folders) were successfully copied (at least one new file copied)
    - `skipped`: how many species were skipped because all their files already existed in the destination (i.e., up-to-date)
    - `missing`: how many species could not be copied because the source folder was not found or had no files
- If `missing > 0` and `overwrite` is False, the function raises `FailedOperation` to signal that some data was not found. This is to prevent silently continuing with incomplete data.
- If no species were actually copied (all skipped because they were already present), it prints a message to that effect.

**Output**:
The function does not return a value.

**Example Usage**:
```python
from dataset_builder import run_copy_matched_species
try:
    run_copy_matched_species(
        src_dataset="./data/train_val_images",
        dst_dataset="./data/haute_garonne",
        matched_species_json="./output/matched_species_train_val_images_haute_garonne.json",
        target_classes=["Aves", "Insecta"],
        overwrite=False,
        verbose=True
    )
except Exception as e:
    print(f"Copy failed: {e}")
```
This will copy all bird and insect species that were present in both datasets from the source into the `./data/haute_garonne` folder. If some species in the matched list have no corresponding folder in the source, the operation fails with an error (unless `overwrite=True` is set to ignore missing).

_In the orchestrator_: This stage is "Copying matching species". The script uses the matched species JSON from prior stage and calls `run_copy_matched_species` with the configured `src_dataset`, `dst_dataset`, and `included_classes`. By default, `overwrite` is False here (so missing species will stop the pipeline, which is usually desired to catch issues). The progress of copying will be shown in the console. After this, the destination dataset directory is populated with the species of interest.

## 5. Post-copy Analysis (Update Dataset Summaries)
After copying, the pipeline runs the analysis step again on the updated datasets. This is essentially a repeat of Stage 2, but now:
- It re-analyzes the destination dataset directory to compute its species list and image counts with the newly copied data.
- It may also re-analyze the source dataset with all classes, just to have a complete picture (this was done in the provided orchestrator code).

In the provided orchestrator, after copying, `run_analyze_dataset` is called on the destination dataset path (with `overwrite=True` to force regeneration of the JSON files for the destination). This produces `dst_dataset_name_species.json` and `dst_dataset_name_composition.json` reflecting the contents of the new dataset. Similarly, the source is analyzed again with a fill class list (not just the target subset) to get a comprehensive composition (`overwrite=True` as well, to refresh). These updated JSON files are used in the next steps (manifest and visualization).

**Note**:
These calls do not introduce new functions; they reuse `run_analyze_dataset` as described earlier. In summary:
- Run `run_analyze_dataset(dst_dataset_path, output_path, prefix=dst_name, target_classes=..., overwrite=True)` to update the destination species/composition JSON.
- Optionally, run `run_analyze_dataset(src_dataset_path, output_path, prefix=src_name, target_classes=ALL_CLASSES, overwrite=True)` to update the source composition for all classes (the example orchestrator uses a constant `CLASS_LIST` of all possible classes)
This stage ensures that the manifest generation and visualizations have the latest data. If you are following along outside the orchestrator, you should manually call `run_analyze_dataset` on the destination folder at this point.

## 6. Manifest Generation (Train / Val split and metadata)
**Function**:
```python
run_manifest_generator(data_dir, output_dir, dataset_properties_path, train_size, random_state, target_classes, threshold, per_species_list=False, export=True) -> Tuple[list, list, list, dict, dict]
```
Now we have a complete dataset in `dst_dataset` with the species of interest. The `run_manifest_generator` function prepares this dataset for machine learning tasks by:
- Optionally grouping less frequent species into an "Other" category based on the `dominant_threshold`.
- Collecting all image file paths and assigning numeric labels to species.
- Splitting the data into training and validation sets according to `train_size`
- Saving manifest files that list all images and their labels, as well as mapping files for species labels, and per-species files lists (if enabled).

It essentially creates the "manifest" or index of the dataset which can be used for model training. This is an orchestration of several steps under the hood.

**Inputs**:
- `data_dir`: Path to the dataset directory to process (this would be the `dst_dataset` path containing class/species folders and images)
- `output_dir`: Directory to save the manifest and related files. Often, you might use the same as `data_dir` or a subdirectory. In the orchestrator example, we passed the destination dataset path for both `data_dir` and `output_dir`, meaning the manifest files are saved into the destination dataset folder.
- `dataset_properties_path`: Path to the JSON file with image counts per species (the _composition JSON_ from analysis). This is used to determine species frequencies. For example, `dst_dataset_name_composition.json` generated in the previous stage.
- `train_size`: Fraction of images to allocate for training (from config, e.g. 0.8 means 80% training, 20% validation)
- `random_state`: Random seed for splitting (to ensure reproducibility of which images go to train vs val)
- `target_classes`: List of classes to include. Only species under these classes will be considered (for the manifest, this should match the classes present in `data_dir`)
- `threshold`: The dominant species threshold (from config `dominant_threshold`). If this is less than 1.0, the function will group the least frequent species such that only the top species (by image count) covering `threshold` fraction of the dataset remain individual, and all others are merged into "Other" category. If `threshold == 1.0`, no grouping happens (all species stay separate categories)
- `per_species_list`(bool, optional): If `True`, the function will also output individual file lists for each species. These would be saved in a subfolder (e.g., `species_lists/`) with one file per species listing its image paths. Default `False` (not generating per-species files)
- `export` (bool, optional): If `True` (default), the function will actually write files to disk. If False, it would just compute and return the data without saving. Typically, we keep this True to save the manifests but if you want to integrate this into another pipeline, directly returning the data might be better.

**Operation**: In broad terms, `run_manifest_generator()` does the following:

a. Dominant species selection: It reads the `dataset_properties_path` JSON to get image counts. If `threshold < 1.0`, it calculates which species constitute the top `threshold` fraction of images (cumulative) and marks them as "dominant". Species outside this group will be combined as "Other". This uses a helper `get_dominant_species_if_needed()` and produces a list of species considered dominant.
b. Collect images: It scans through `data_dir` and collects all image file paths and their species labels. This returns a fill list of images (`image_list`) and a mapping `species_dict` (species name -> label ID). If an "Other" grouping is used, multiple species may share the label "Other"
c. Generate composition: It computes the final species image counts in this processed set (after any grouping) as `species_composition` (a dict from species name to count)
d. Train/Val split: It randomly splits `image_list` into a training list and validation list according to `train_size` and `random_state`. Each list is a subset of `image_list`. 
e. Export files: If `export=True`, it writes out several files (filenames are noted in the docstring):

- `dataset_manifest.parquet`: a Parquet file containing the entire image list with their labels (and possibly other metadata)
- `train.parquet` & `val.parquet`: Parquet files for the training and validation splits
- `dataset_species_labels.json`: a JSON mapping label IDs to species names (this is effectively the label dictionary, including "Other" if used)
- `species_composition.json`: a JSON of species name -> image count in the final dataset
- `species_lists/` directory (if per `per_species_list=True`): contains one JSON or text file per species with the list of that species image file paths

The function uses helpers to perform the export (e.g., `export_dataset_files`) and prints a summary of how many species and images are in total, train, and val sets.

f. Return values: It returns a tuple of five elements: `(image_list, train_data, val_data, species_dict, species_composition)`. These are all Python objects corresponding to the above data:
- `image_list`: list of all image path and label entries (each entry might be a tuple or object with image and label)
- `train_data`: the training subset of `image_list`
- `val_data`: the validation subset
- `species_dict`: dict mapping label IDs (or indices) to species names (or vice versa, depending on implementation; docstring suggests label ID to species name mapping)
- `species_composition`: dict of species name to image count in the dataset

**Output Files**: To summarize, important outputs on disk include:
- `dataset_manifest.parquet`: full dataset index
- `train.parquet / val.parquet`: train and validation splits
- `dataset_species_labels.json`: mapping of species labels (IDs) to names
- `species_composition.json`: final counts (after grouping if applied)
- (optional) `species_list/`: directory with per-species listing files (if enabled)

These files can be found in `output_dir`. If you used the dataset directory as `output_dir`, they will appear there. Ensure you have write permission to the chosen `output_dir`

**Example Usage**:
```python
from dataset_builder import run_manifest_generator
run_manifest_generator(
    data_dir="./data/haute_garonne",                 # the prepared dataset
    output_dir="./data/haute_garonne",              # save outputs in the same folder
    dataset_properties_path="./output/haute_garonne_composition.json",
    train_size=0.8,
    random_state=42,
    target_classes=["Aves", "Insecta"],
    threshold=0.5,
    per_species_list=False,
    export=True
)
```
In this example, since `threshold=0.5`, species in _Haute-Garonne dataset_ that make up 50% of images will remain separate, and the rest will be grouped as "Other" in the manifest. The function will output the files listed above into `./data/haute_garonne` and print a summary, for example:
```bash
Total species (with Other): 15
Total Images: 5000 | Train: 4000 | Val: 1000
```
(The exact numbers depend on your dataset)
_In the orchestrator_: This is the "Generating dataset manifests" stage. It calls `run_manifest_generator` on the destination dataset directory and uses the destination composition JSON from earlier analysis. The manifest files are saved (in the example code, into the destination dataset folder itself). After this stage, the new dataset is fully prepared for model training, with manifests and label files ready to use.

## 7. Visualization (Plots and Venn Diagrams)
The final stages involve generating visualizations to help understand the dataset. There are two main parts: distribution plots (bar charts and cumulative distribution curves) and Venn diagrams (to visualize species overlap). The orchestrator runs both.

a. Distribution Plots (Composition Bar Charts & CDF/PPF Curves)
**Function**: `run_visualization(src_dataset_path, dst_dataset_path, output_dir, target_classes_src, target_classes_dst, verbose=False, overwrite=False)`
This function creates visual representations of the source and destination datasets. It will generate for each specified class:
- A horizontal bar chart showing the number of images per species in that class (for either dataset).
- A cumulative distribution plot (sometimes called PPF - Percentage of Population Function) showing the cumulative percentage of images versus number of species, to illustrate how concentrated the dataset is.

These plots are useful for seeing the long-tail distribution of species and how many species account for most of the images.

**Inputs**:
- `src_dataset_path / dst_dataset_path`: Paths to the source and destination dataset directories. These are used just to derive dataset names and to locate the composition JSON files (which are assumed to have been created in the output directory).
- `output_dir`: The base directory where plots will be saved. The function will create subdirectories under this for the plots.
- `target_classes_src / target_classes_dst`: Lists of classes to visualize for source and destination respectively. You may want to visualize all classes for the source (especially if it's a large dataset), and only the included classes for the destination. In the orchestrator example, `target_classes_src` was set to a full class list (all classes) and `target_classes_dst` to the subset (Aves, Insecta).
- `verbose`: If True, prints log messages for each plot (processing info).
- `overwrite`: If True, will regenerate plots even if they already exist. If False, it will skip creating a plot if the corresponding image file is already present.

**Operation**: Internally, run_visualization will:
- Determine the dataset names from the paths (last folder name).
- Ensure output directories exist for placing the plots (it typically creates an output structure like output_dir/plots/[DatasetName]/composition/ and output_dir/plots/[DatasetName]/ppf/).
- For each class in target_classes_src, and for each class in target_classes_dst, it will generate plots. It does this in parallel using multiple processes (to speed up if many classes).
- The actual plotting for each class is done by an internal helper. This helper will read the appropriate composition JSON (for source or dest), then:
    - Create a bar chart of species vs image count for that class.
    - Create a cumulative distribution plot (CDF/PPF curve) for that class.
    - Save the plots as PNG files.
- The bar charts show species on the Y-axis (sorted by count) and number of images on the X-axis. Each bar also has a label indicating the count and percentage of the dataset that species represents.
- The cumulative distribution (PPF) plot has X-axis = number of species (ranked by frequency) and Y-axis = cumulative percentage of images. It plots a curve and marks points where, for example, 50%, 80%, 90% of images are reached. The function marks these thresholds with horizontal lines and annotations (e.g., "90%" line), and it annotates how many species are needed to reach those percentages. This helps to see if a few species dominate the dataset.
- Each plot is saved to a file. Filenames follow the pattern:
    - For source: `plots/<SrcDatasetName>/<composition|ppf>/<SrcDatasetName>_<Class>_<bar|ppf>.png`
    - For destination: `plots/<DstDatasetName>/<composition|ppf>/<DstDatasetName>_<Class>_<bar|ppf>.png`
- Examples: `plots/train_val_images/composition/train_val_images_Aves_bar.png` or `plots/haute_garonne/ppf/haute_garonne_Insecta_ppf.png`.
- If a plot file already exists and `overwrite=False`, it will skip re-creating that specific plot.
- The function itself returns `None` (its goal is producing image files).

**Example Usage**:
```python
from dataset_builder import run_visualization, venn_diagram
run_visualization(
    src_dataset_path="./data/train_val_images",
    dst_dataset_path="./data/haute_garonne",
    output_dir="./output",
    target_classes_src=["Actinopterygii","Amphibia","Animalia","Arachnida","Aves",
                         "Chromista","Fungi","Insecta","Mammalia","Mollusca",
                         "Plantae","Protozoa","Reptilia"],  # e.g., all classes
    target_classes_dst=["Aves","Insecta"],
    verbose=True,
    overwrite=False
)
```
This would generate plots for all classes in the source (global dataset) and for Aves & Insecta in the destination. You would find images in `./output/plots/train_val_images/...` and `./output/plots/haute_garonne/...`. Open these images to inspect species distributions. For instance, the bar chart for Aves in Haute-Garonne will show each bird species on the Y-axis with a bar length equal to its image count, and the PPF plot for Haute-Garonne Aves will show how cumulative image coverage increases with each additional species.

_In the orchestrator_: This is the "Generating visualization" stage. The script calls `run_visualization` with `CLASS_LIST` (all classes) for the source and included_classes for the destination. Plots are saved under the configured `output_dir` (e.g., `./output/plots/`). This provides a visual summary of both the original dataset and the new subset dataset.

b. Venn Diagrams (Species Overlap)
**Function**: `venn_diagram(dataset_1_path, dataset_2_path, set_1_name, set_2_name, diagram_name, target_classes=[], save_path=None, verbose=False, overwrite=False)`
The `venn_diagram` function creates a Venn diagram illustrating the overlap in species between two datasets. It essentially takes two species-list JSONs (like those from `run_analyze_dataset`) and visualizes how many species are unique to `dataset1`, unique to `dataset2`, and shared by both. This complements the numeric cross-reference by providing a graphical representation.

**Inputs**:
- `dataset_1_path / dataset_2_path`: Paths to the two JSON files containing species lists for the datasets to compare. For example, you could use the source dataset species JSON and the crawled (or destination) species JSON.
- `set_1_name / set_2_name`: Labels to display for the two sets (these appear as titles for each circle in the Venn diagram). Typically, you use dataset names or short identifiers.
- `diagram_name`: Title for the chart, describing what the Venn diagram represents (e.g., "Species Overlap Between Datasets").
- `target_classes` (list, optional): If provided, only species of those classes will be considered in the overlap. If empty or not provided, all species in the JSONs are considered.
- `save_path` (str, optional): File path to save the Venn diagram image (PNG recommended). If not provided, the plot will be shown interactively (which is usually not desirable in automated runs; you should provide a path when running in scripts).
- `verbose`: If True, prints a text summary of the overlap counts to console (how many shared, etc.).
- `overwrite`: If False and the save_path file already exists, it will skip generating the diagram (to prevent redoing work).

**Operation**:
The function loads both JSON files (dictionaries of class -> species list). It then aggregates all species from each (optionally filtering by `target_classes`) into two sets:
- `set_1`: all species in `dataset1` (within the target classes if provided)
- `set_2`: all species in `dataset2` (within the target classes)
This uses an internal helper `_aggregate_all_species` which collects all species names across classes into a Python set. The result is two sets of species names.
Using these two sets, it calculates:
- `only_dataset_1` = number of species only in `set_1` (not in `set_2`).
- `only_dataset_2` = number of species only in `set_2`
- `shared_species` = number of species in the intersection of `set_1` and `set_2` (present in both)
- It also calculates `no_in_common_species = len(set_1 ^ set_2)` which is the symmetric difference (species in one or the other but not both)

It then creates a Venn diagram with two circles (using `matplotlib_venn.venn2`). Initially, `venn2` will label the regions with raw counts, but the code replaces those labels with the numbers computed above to ensure accuracy:
- The left circle ("10" region id) get `only_dataset_1` count.
- The right circle ("01" region) gets `only_dataset_2`.
- The overlapping area ("11" region) get `shared_species`.

It then composes a summary text with total species in each dataset and total shared, and logs it if verbose. This summary text is also added to the plot as a text annotation below the venn diagram for clarity.
Finally, it sets the title of the plot to `diagram_name` and either saves the figure to `save_path` or display it. If saving, it will create the directory if needed and output a PNG file.

**Output**:
The primary output is the Venn diagram image (saved to `save_path`). The function itself returns `None`. If `verbose=True`, you'll see console output of the summary as well. For example:
```bash
Total species in GlobalDataset: 5000
Total species in HauteGaronne: 200
Total shared species: 180
Total species that is not in common: 20
```
These numbers would also be embedded in the diagram.

**Example Usage**:
```python
venn_diagram(
    dataset_1_path="./output/train_val_images_species.json",
    dataset_2_path="./output/haute_garonne_species.json",
    set_1_name="GlobalDataset",
    set_2_name="HauteGaronne",
    diagram_name="Species Overlap Between Datasets",
    target_classes=["Aves", "Insecta"],
    save_path="./output/Global_vs_HauteGaronne_venn.png",
    verbose=True,
    overwrite=True
)
```
This will generate a Venn diagram showing how many bird and insect species are unique to the global dataset, unique to Haute-Garonne, and shared by both. The image will be saved as `Global_vs_HauteGaronne_venn.png`. If run again without changing `overwrite`, it would `overwrite` the existing image (since we set `overwrite=True` here).

_In the orchestrator_: Two Venn diagrams are generated at the end:
- One considering all classes, comparing the full source vs crawled dataset species (this gives an overall overlap picture).
- Another considering only the target (included) classes. This second diagram is focused on the classes of interest (which might effectively be the same if the crawled data only has those classes anyway). They save these diagrams to files (with different filenames). Each call to `venn_diagram` in the script passes the source species JSON and the crawled JSON (not the destination one, interestingly they compare original source vs original crawled list). You can adapt which files to compare depending on what overlap you want to visualize (source vs target, or source vs crawled)