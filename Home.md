# Python Dataset Generation

## Overview

The dataset is generated using Python with NumPy and Pandas.

The generator creates 10 million records in batches of 250,000 to avoid loading the entire dataset into memory at once.

## Technologies

- Python
- NumPy
- Pandas
- pathlib
- random
- datetime
- time

## Configuration

| Parameter | Value |
|---|---|
| TOTAL_ROWS | 10,000,000 |
| CHUNK_SIZE | 250,000 |
| RANDOM_SEED | 42 |
| OUTPUT_DIR | Drinking_Water_Dataset |
| SAVE_CSV | True |
| SAVE_PARQUET | False |

## Generation Process

1. Configure dataset size and output directory.
2. Initialize random seeds.
3. Define product and marketplace master data.
4. Generate product identifiers.
5. Generate packaging and water attributes.
6. Generate prices and discounts.
7. Generate seller and marketplace attributes.
8. Generate geographic attributes.
9. Generate date and sales attributes.
10. Assemble exactly 55 columns.
11. Validate the batch dimensions.
12. Save each batch as a CSV file.
13. Generate a dataset manifest.

## Run the Generator

Install dependencies:

    pip install numpy pandas

Execute:

    python drinking_water_dataset_generator.py

## Expected Output

Drinking_Water_Dataset/

    drinking_water_part_0001.csv
    drinking_water_part_0002.csv
    ...
    drinking_water_part_0040.csv
    dataset_manifest.json

## Reproducibility

The random seed is set to 42 to support reproducible generation using the same code and software environment.

## Notes

Parquet output is optional and disabled by default. It requires pyarrow.