[Français](README.fr.md) | English

# Grade Analyzer

A command-line program that reads a CSV file containing grades, calculates averages by student or by subject, and displays the highest and lowest grades.

## Features

- Reads a CSV file in the `name,subject,grade` format.
- Calculates averages by student or by subject using the `--par` option.
- Displays the highest and lowest grades.
- Ignores rows where the grade is not an integer and reports how many rows were ignored.
- Displays a clear error message if the file cannot be found.

## Installation

Tested with Python 3.14. No external libraries are required to use the program.

For testing, install `pytest`:

```bash
py -m pip install pytest
```

## Usage

```bash
py analyse.py
py analyse.py --fichier invalid.csv
py analyse.py --par matiere
py analyse.py --help
```

## Tests

From the project root directory, run:

```bash
py -m pytest
```

## Project Structure

- `analyse.py`: file reading and calculations.
- `test_analyse.py`: automated tests.
- `notes.csv`: sample data file.
- `invalid.csv`: test data containing an invalid row.

## Known Limitations

- Decimal grades (such as `14.5`) are considered invalid.
- A name containing a comma breaks the reading process.
- Two different spellings of the same name are treated as two separate students.

## Future Improvements

- Support decimal grades using Python's `csv` module.
- Export the results.