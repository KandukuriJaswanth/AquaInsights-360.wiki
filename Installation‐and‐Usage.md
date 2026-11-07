# Installation and Usage

## Requirements

- Python 3.10 or later recommended.
- NumPy.
- Pandas.
- Microsoft Power BI Desktop.
- Git.

## Python Installation

Install dependencies:

    pip install numpy pandas

Optional Parquet support:

    pip install pyarrow

## Run Dataset Generator

    python drinking_water_dataset_generator.py

## Expected Output

Drinking_Water_Dataset/

    drinking_water_part_0001.csv
    drinking_water_part_0002.csv
    ...
    drinking_water_part_0040.csv
    dataset_manifest.json

## Import into Power BI

1. Open Power BI Desktop.
2. Select Get Data.
3. Select Folder.
4. Choose the Drinking_Water_Dataset directory.
5. Select Combine and Transform Data.
6. Verify all 55 columns.
7. Confirm data types.
8. Apply transformations.
9. Load the dataset.
10. Create the date table and DAX measures.
11. Build the dashboard pages.

## Performance Considerations

The complete dataset contains 10 million rows.

Use an appropriate computer, sufficient memory and storage. Consider Parquet, incremental processing or Microsoft Fabric for large-scale workflows.

The Power BI report may require optimization depending on the model size and available system resources.