# Reference Cleaning Tool

This repository provides tools to streamline the process of handling reference lists by identifying and removing duplicate entries,normalizing data for consistency, and organizing outputs for cleaner datasets.

## Core Functionalities

The scripts primarily perform the following actions:
1.  **Read Data**: Ingest bibliographic entries from specified input files located in an `input/` directory.
2.  **Normalize Data**: Standardize text fields (e.g., titles, authors) by converting to lowercase, removing special characters, and normalizing whitespace to ensure accurate comparisons.
3.  **Identify Duplicates**: Employ various strategies to find duplicate entries both within and across files. This includes comparing DOIs, or generating composite keys from specified fields (like title, authors, and publication year) and checking for exact matches or high similarity scores.
4.  **Log Activities**: Record the process, including files read, duplicates found, and errors encountered, into log files stored in a `logs/` directory.
5.  **Output Results**:
    * Write unique, deduplicated entries to new files in an `output/` directory.
    * Store detailed information about the identified duplicates (original vs. duplicate) in text files within a `duplicates/` directory (or `output/` for `clean_all.py`).

## Script Breakdown

### 1. `clean_xlsx.py` - Excel Deduplicator
* **Input**: Reads `.xls` and `.xlsx` files from the `input/` directory.
* **Deduplication Logic**:
    * Generates a comparison key for each row based on user-defined columns (default: 'Article Title', 'Authors', 'Publication Year').
    * Identifies duplicates if these generated keys match across entries.
* **Output**:
    * Unique entries are saved to `output/deduplicated.xlsx`.
    * Duplicate details are logged to `duplicates/excel_duplicates_{input_folder_name}.txt`.
    * Process logs are saved to `logs/excel_deduplication_{input_folder_name}.log`.

### 2. `clean_bib.py` - BibTeX Deduplicator
* **Input**: Reads `.bib` files from the `input/` directory.
* **Deduplication Logic**:
    * **Method 1 (DOI Match)**: Identifies entries with identical DOIs.
    * **Method 2 (Similarity Match)**: If DOIs don't match or are absent, it calculates the similarity between normalized titles and authors. Entries are considered duplicates if title similarity is > 0.95 and author similarity is > 0.8.
* **Output**:
    * Unique entries are saved to `output/bib_deduplicated_{input_folder_name}.bib`.
    * Duplicate details are logged to `duplicates/bib_duplicates_{input_folder_name}.txt`.
    * Process logs are saved to `logs/bib_deduplication_{input_folder_name}.log`.

### 3. `clean_csv.py` - CSV Deduplicator
* **Input**: Reads `.csv` files from the `input/` directory (attempts UTF-8 encoding first, then Latin-1).
* **Deduplication Logic**:
    * Generates a comparison key for each row based on specified columns (default: 'Item Title', 'Authors', 'Publication Year').
    * Uses the `pydash` library to group entries by these keys and identify duplicates.
* **Output**:
    * Unique entries are saved to `output/csv_deduplicated_{input_folder_name}.csv`.
    * Duplicate details are logged to `duplicates/csv_duplicates_{input_folder_name}.txt`.
    * Process logs are saved to `logs/csv_deduplication_{input_folder_name}.log`.

### 4. `clean_all.py` - Multi-Format Deduplicator & Converter
* **Input**: Reads `.bib`, `.csv`, and `.xlsx` files from the `input/` directory.
* **Data Conversion**:
    * Converts entries from CSV and Excel files into a standardized BibTeX-like dictionary structure, mapping relevant columns (e.g., 'Item Title' or 'Article Title' to 'title', 'Authors' to 'author', etc.).
* **Deduplication Logic**:
    * **Method 1 (DOI Match)**: Considers entries duplicates if their DOIs match (after normalization).
    * **Method 2 (Title Match)**: If DOIs are absent or don't match, it considers entries duplicates if their normalized titles match.
* **Output**:
    * All unique entries (converted to the standard format) are saved to `output/deduplicated_{input_folder_name}.csv`.
    * Details of identified duplicates are saved to `output/duplicates_{input_folder_name}.txt`.
    * Process logs are saved to `logs/all_formats_deduplication_{input_folder_name}.log`.
    * *(Note: Contains a function to export to BibTeX, but the main execution flow outputs to CSV.)*

## General Usage Pattern

1.  Place input files into an `input/` directory (you might need to create this). The scripts use the name of this input directory for naming log and duplicate files.
2.  Run the desired Python script.
3.  Check the `output/` directory for deduplicated files.
4.  Check the `duplicates/` (or `output/` for `clean_all.py`) directory for details on removed duplicates.
5.  Check the `logs/` directory for processing logs.

*(Remember to install the necessary Python packages listed in the `requirements.txt` files for each script before running them.)*