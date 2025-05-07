# Configuration

The pipeline is driven by a YAML configuration file (by default named `config.yaml`). This config specifies what classes to include, where datasets are located, crawling parameters, split ratios, etc. The configuration has four top-level sections: `global`, `paths`, `web_crawl`, and `train_val_split`.

```yaml
global:
  included_classes: ["Aves", "Insecta"]       # Only process these classes (e.g., Birds and Insects)
  verbose: false                              # Whether to print detailed logs
  overwrite: false                            # Whether to overwrite existing output files

paths:
  src_dataset: "./data/train_val_images"      # Path to source dataset (must exist and contain class folders)
  dst_dataset: "./data/haute_garonne"         # Path to destination dataset (will be created if not exists)
  web_crawl_output_json: "./output/haute_garonne.json"  # File path for web crawl output (species list)
  output_dir: "./output"                      # Directory for all intermediate outputs (must exist or be creatable)

web_crawl:
  total_pages: 104                            # Number of pages to crawl from the website
  base_url: "https://www.inaturalist.org/check_lists/32961-Haute-Garonne-Check-List?page="
  delay_between_requests: 1.0                 # Delay in seconds between page requests

train_val_split:
  train_size: 0.8                             # Fraction of images to use for training set
  random_state: 42                            # Random seed for train/val split
  dominant_threshold: 0.5                     # Threshold for "dominant species" cumulative coverage
```

**Configuration Sections and Fields**
- `global`: General pipeline settings
    - `included_classes` (list of str): Taxonomic classes to include in processing.
    Only species belonging to these classes will be considered at each stage. _Must contain at least one entry or a `ConfigError` is raised._
    - `verbose` (bool): If `true`, the functions will print more detailed information and logs to the console (and log file, if logging is enabled)
    - `overwrite` (bool): If `true`, allows overwriting of certain outputs. For example, analysis functions will re-generate JSON outputs even if they exists, and visualization plots will be replaced if already present. Generally keep this `false` to avoid intentional overwrites unless updating results intentionally.

- `paths`: Locations for datasets and outputs
    - `src_dataset` (str): Path to the source dataset directory (the original dataset containing all species). This directory should exist and contain sub-diretories named after each class, with species subfolders inside.
    - `dst_dataset` (str): Path to the destination dataset directory that will be built. If it does not exist, you should create an empty directory at this path. If you use the orchestrator, it will also attempt to `os.makedirs()` on this. After running the pipeline, this directory will contain the selected class/species subfolders and images.
    - `web_crawl_output_json` (str): File path for storing species data gathered from the web crawl stage. Typically, this is a jSON file (e.g., `haute_garonne.json`) under an output directory. If the file already exists and `overwrite:false`, the crawl will be skipped.
    - `output_dir` (str): Directory for output files (analysis results, manifests, plots, etc). This should exist or be creatable. The script uses it to save JSON summaries, manifest files, and visualization images. (In the example, `./output` is used for all outputs.)

- `web_crawl`: Settings for the web crawling stage
    - `base_url` (str): The base URL of the website to scrape for species. This should be a URL that lists species on multiple pages.
    For example, an iNaturelist checklist for a region (as in the example above) where page numbers are appended to the URL where page numbers are appended to the URL. The crawler will fetch pages starting from this URL.
    - `total_pages` (int): How many pages to crawl. Set this to the number of pages you want to retrieve (or the total number available). Must be a positive integer.
    - `delay_between_requests` (float): Delay (in seconds) between HTTP requests to avoid overwhelming the server. This should be > 0 (a small delay like 0.5 to 1 second is usually fine).

- `train_val_split`: Parameters for splitting the dataset and defining dominant species
    - `train_size` (float): Proportion of the dataset to allocate to the training set (the rest goes to validation).
    - `random_state` (int): Random seed for reproducibility of the train/val split. Use a fixed integer to get the same split every run (or set differently to shuffle). Must be non-negative.
    - `dominant_threshold` (float): Threshold (<= 1.0) for identifying "dominant" species by image count. This is used to possibly group less frequent species into an "Other" category.
    For example, 0.5 means the species together account for 50% of the images in a class will be considered dominant, and the rest may be grouped as "Other". If set to 1.0, no grouping occurs (all species remain separate). This value must be > 0 and <=1.

**Loading and Validating Config**: The package provides helper functions to read and check the config. You typically won't need to call these manually when using the orchestrator (it does this for you), but it's useful for custom usage:
```python
from dataset_builder import load_config, validate_config

config = load_config("config.yaml")
validate_config(config)
```
If the config file is missing or has invalid YAML, `load_config()` will raise an error (e.g., `FileNotFoundError` or `yaml.YAMLError`). If the content is loaded but fails validation (missing sections/fields or invalid values), `validate_config` raises a `ConfigError` explaining the issue (e.g., missing key, wrong type, or rule violation).

**Note**: The config validation ensures that required directories exist before proceeding. Ensure that `src_dataset` (and if possible `dst_dataset` and `output_dir`) are created as actual directory. If not, you may get a `ConfigError` like _"Path ... does not exist. Please create it and try again"_.