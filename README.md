# Transcriptomics in evo-devo

Data and code for the session "Transcriptomics in evo-devo" of the course "New technologies for developmental evolutionary biology studies".

## Repository structure

- **data/**: RNA-seq and ATAC-seq datasets used in the session (`rnaseq_counts.txt`, `atac_counts.txt`).
- **course_code/**: R Markdown files with the analysis workflow:
  - `NewTech_EvoDevo_mfuzz_activity_stepbystep.Rmd`: step-by-step version.
  - `NewTech_EvoDevo_mfuzz_activity_compact.Rmd`: same analysis with reusable functions.

## Requirements

- R and RStudio
- Internet connection (missing R packages are installed on the first run)

## Usage

1. Download or clone this repository.
2. Open one of the `.Rmd` files in RStudio.
3. In the first chunk, set `data_path` (the folder with the input files) and `wd` (the folder where your results will be saved).
4. Run the chunks in order, or click Knit.

## License

This repository is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
