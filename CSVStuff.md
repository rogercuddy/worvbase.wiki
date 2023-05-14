[Create CSV](create-csv)

## docstring
```python
"""
create_testing_csvs.py

This module contains functions for creating CSV files with randomized data, useful for testing applications
that process CSV files. 

Key Functions:
---------------
- check_csv_directory(directory_name: str = None) -> str:
    Checks if a supplied directory exists and creates a new one if not. If directory_name is None, 
    a timestamped directory is created in the system's temp directory.
    
- generate_random_value(column_type: str) -> str:
    Generates a random value based on the specified type. The type can be 'string', 'int', 'float', or 'exp'.

- create_csv_files(base_file_name: str, csv_directory: str = None, rows: int = 10, cols: int = 10, 
                   randomize_pct: float = 0.1, print_instead: bool = False) -> list:
    Creates two CSV files with random data. A certain percentage of values in the second file are randomly altered.
    It returns a list of differences between the two CSV files.

Example usage:
--------------
import create_testing_csvs as ctc

directory = ctc.check_csv_directory("test_directory")
ctc.create_csv_files("test_file", directory, rows=20, cols=5, randomize_pct=0.2)

This module also contains a main function that accepts command-line arguments for the parameters of create_csv_files.
For help with these arguments, run:
python create_testing_csvs.py --help
"""
```

## give main
```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="Generate two CSV files with random data.")

    parser.add_argument('--base_file_name', default='test', 
                        help='The base name for the output CSV files.')
    
    parser.add_argument('--csv_directory', default=None,
                        help='The directory to put the generated CSV files into. If not provided, a directory with a name that includes a timestamp will be created in the system temp directory.')

    parser.add_argument('--rows', type=int, default=10, 
                        help='The number of rows in each CSV file. Defaults to 10.')
    
    parser.add_argument('--cols', type=int, default=10, 
                        help='The number of columns in each CSV file. Defaults to 10.')
    
    parser.add_argument('--randomize_pct', type=float, default=0.1,
                        help='The percentage of values to change in the second CSV file. Should be in the range [0, 1]. Defaults to 0.1.')
    
    parser.add_argument('--print_instead', action='store_true',
                        help='If set, print the CSV data to the console instead of saving it as files.')

    args = parser.parse_args()

    create_csv_files(
        base_file_name=args.base_file_name,
        csv_directory=args.csv_directory,
        rows=args.rows,
        cols=args.cols,
        randomize_pct=args.randomize_pct,
        print_instead=args.print_instead,
    )

if __name__ == "__main__":
    main()

```

## create csv
```python
import os
import csv
import random
import pandas as pd
from enum import Enum
from io import StringIO
from pathlib import Path
import datetime
import logging

logging.basicConfig(level=logging.INFO)


class ColumnType(Enum):
    STRING = 'string'
    INT = 'int'
    FLOAT = 'float'
    EXP = 'exp'


def check_csv_directory(directory_name: str = None) -> str:
    """
    Checks if the supplied directory exists. If non value is passed in then it creates a timestamped directory under
        the system temp dir and returns the directory path as a string.

    Args:
        directory_name: Optional. The name of the directory to create. If not provided, a directory with a name that
        includes a timestamp will be created in the system temp directory.

    Returns:
        The directory path as a string.

    Raises:
        Exception: If the directory does not exist.

    """
    if directory_name is None:
        directory_name = f'csv_generation_{datetime.datetime.now().strftime("%Y_%m_%d_%H_%M_%S")}'
        directory_path = Path().cwd() / directory_name
        logging.info(f'Creating directory: {directory_path}')
        directory_path.mkdir(parents=True, exist_ok=True)
    else:
        directory_path = Path(directory_name).resolve()

    if not directory_path.exists():
        directory_path.mkdir(parents=True, exist_ok=True)

    return str(directory_path)


def generate_random_value(column_type: object) -> object:
    """
    Generates a random value based on the type specified.

    Args:
        column_type (str): The type of value to generate. Must be one of 'string', 'int', 'float', or 'exp'.

    Returns:
        str: A string representing the generated value.

    Raises:
        ValueError: If column_type is not 'string', 'int', 'float', or 'exp'.
    """
    if column_type == ColumnType.STRING:
        return ''.join(random.choice('abcdefghijklmnopqrstuvwxyz') for _ in range(5))
    elif column_type == ColumnType.INT:
        return str(random.randint(1, 100))
    elif column_type == ColumnType.FLOAT:
        return str(round(random.uniform(1.0, 100.0), 2))
    elif column_type == ColumnType.EXP:
        return "{:e}".format(random.uniform(1.0, 100.0))
    else:
        raise ValueError(f"Invalid column_type: {column_type}. Must be 'string', 'int', 'float', or 'exp'.")


def create_csv_files(base_file_name: str, csv_directory: str = None, rows: int = 10, cols=10,
                     randomize_pct: float = 0.1, print_instead: bool = False):
    """
    Creates two CSV files with random data, with some values in the second file changed.

    Args:
        base_file_name (str): The base name for the output CSV files.
        csv_directory(str): The directory to put the generated CSV files into
        rows (int): The number of rows in each CSV file.
        cols (int): The number of columns in each CSV file.
        randomize_pct (float): The percentage of values to change in the second CSV file.
        print_instead (bool, optional): Whether to print the CSV data to the console instead of saving it as files.
            Defaults to False.

    Returns:
        list of tuple: A list of differences between the two CSV files, each represented as a tuple
            (row number, column number, CSV1 value, CSV2 value).

    Raises:
        ValueError: If rows or cols is not greater than 0, or if randomize_pct is not in the range [0, 1].
    """
    if not rows > 0:
        raise ValueError("Number of rows must be greater than 0.")
    if not cols > 0:
        raise ValueError("Number of columns must be greater than 0.")
    if not (0 <= randomize_pct <= 1):
        raise ValueError("Randomization percentage must be in the range [0, 1].")

    column_types = [ColumnType.STRING, ColumnType.INT, ColumnType.FLOAT, ColumnType.EXP] * cols
    column_types = column_types[:cols]

    csv1_data = StringIO()
    csv2_data = StringIO()

    # Generate CSV 1
    writer = csv.writer(csv1_data, lineterminator='\n')
    for _ in range(rows):
        row = [generate_random_value(column_types[col]) for col in range(cols)]
        writer.writerow(row)

    # Generate CSV 2 with random changes
    csv1_data.seek(0)
    reader = csv.reader(csv1_data)
    writer = csv.writer(csv2_data, lineterminator='\n')
    for row in reader:
        new_row = [generate_random_value(column_types[col]) if random.random() < randomize_pct else val for col, val in
                   enumerate(row)]
        writer.writerow(new_row)

    # Generate a list of differences
    df1 = pd.read_csv(StringIO(csv1_data.getvalue()), header=None)
    df2 = pd.read_csv(StringIO(csv2_data.getvalue()), header=None)
    differences = [(i, j, df1.iloc[i, j], df2.iloc[i, j])
                   for i in range(df1.shape[0])
                   for j in range(df1.shape[1])
                   if df1.iloc[i, j] != df2.iloc[i, j]]

    if print_instead:
        print("CSV1:\n", csv1_data.getvalue())
        print("CSV2:\n", csv2_data.getvalue())
    else:
        csv_directory = check_csv_directory(csv_directory)
        with open(f'{csv_directory}{os.sep}{base_file_name}_1.csv', 'w') as file:
            file.write(csv1_data.getvalue())
        with open(f'{csv_directory}{os.sep}{base_file_name}_2.csv', 'w') as file:
            file.write(csv2_data.getvalue())

    return differences


if __name__ == "__main__":
    diffs = create_csv_files('base_file', csv_directory=None, rows=10, cols=5, randomize_pct=0.2, print_instead=True)
    for diff in diffs:
        print(f"Column: {diff[1]}, Row: {diff[0]}, CSV1 Value: {diff[2]}, CSV2 Value: {diff[3]}")
```

## tests
```python
from pathlib import Path

import pytest

from scripts.create_comparison_csvs import check_csv_directory, generate_random_value, create_csv_files, ColumnType


def test_check_csv_directory():
    # Test with no directory name provided
    directory = check_csv_directory()
    assert Path(directory).exists()

    # Test with a valid directory name provided
    directory = check_csv_directory('test_directory')
    assert Path(directory).exists()

    # Clean up test_directory
    Path('test_directory').rmdir()


def test_generate_random_value():
    # Test for each column type
    for column_type in ColumnType:
        value = generate_random_value(column_type)
        if column_type == ColumnType.STRING:
            assert isinstance(value, str)
        elif column_type == ColumnType.INT:
            assert value.isdigit()
        elif column_type == ColumnType.FLOAT:
            assert '.' in value
        elif column_type == ColumnType.EXP:
            assert 'e' in value

    # Test for invalid column type
    with pytest.raises(ValueError):
        generate_random_value('invalid_type')


def test_create_csv_files(tmpdir):
    # Test with print_instead = True
    diffs = create_csv_files('test', rows=5, cols=5, print_instead=True)
    # Test with print_instead = False
    csv_directory = tmpdir.mkdir('csvs')
    diffs = create_csv_files('test', csv_directory=str(csv_directory), rows=5, cols=5, print_instead=False)
    # Check if the files are created
    assert Path(csv_directory / 'test_1.csv').exists()
    assert Path(csv_directory / 'test_2.csv').exists()


def test_create_csv_files_diffs():
    # Test that differences are correctly detected when randomize_pct = 1
    diffs = create_csv_files('test', rows=5, cols=5, randomize_pct=1, print_instead=True)
    assert len(diffs) == 5 * 5  # All values should be different

    # Test that no differences are detected when randomize_pct = 0
    diffs = create_csv_files('test', rows=5, cols=5, randomize_pct=0, print_instead=True)
    assert len(diffs) == 0  # No values should be different


def test_create_csv_files_zero_rows_cols():
    # Test with zero rows and cols
    with pytest.raises(ValueError):
        create_csv_files('test', rows=0, cols=0)


def test_create_csv_files_negative_randomize_pct():
    # Test with negative randomize_pct
    with pytest.raises(ValueError):
        create_csv_files('test', randomize_pct=-0.1)


def test_create_csv_files_large_randomize_pct():
    # Test with large randomize_pct
    with pytest.raises(ValueError):
        create_csv_files('test', randomize_pct=1.1)


def test_create_csv_files_single_col_type():
    # Test with single type of column
    diffs = create_csv_files('test', rows=5, cols=1, randomize_pct=1, print_instead=True)
    assert len(diffs) == 5  # All values should be different


def test_generate_random_value_empty_string():
    # Test with an empty string
    with pytest.raises(ValueError):
        generate_random_value('')


def test_create_csv_files_zero_randomize_pct():
    # Test with zero randomize_pct
    diffs = create_csv_files('test', rows=5, cols=5, randomize_pct=0, print_instead=True)
    assert len(diffs) == 0  # No values should be different


def test_generate_random_value_invalid_type():
    # Test with an invalid type
    with pytest.raises(ValueError):
        generate_random_value('invalid_type')

```
