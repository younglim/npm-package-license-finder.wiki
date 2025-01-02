
#### **Overview of license-formatting.js**
The script processes two CSV files to generate a formatted text file summarizing licensing information. Its primary function is to map license terms to dependencies using a provided CSV of license terms and another CSV of dependency data, and then output a neatly formatted .txt file.

Input Files:

inputCsvPath: Contains information about dependencies, licenses, authors, and optional terms.

termsCsvPath: Contains mappings of licenses to their respective terms.

Output File:

A .txt file with the formatted details of licenses, dependencies, authors, and terms.

#### **Key Functionalities**

1. **License Parsing (parseLicense function)**
* Extracts the first occurring license from license strings with more than a single license.
* Handles:
  1. Parentheses and quotation marks.
  2. Multi-option licenses separated by "OR" or commas.
  3.Example:
    Input: "GPL-3.0 OR MIT"
    Output: GPL-3.0

2. **Loading License Terms (termsCsvPath)**

* Reads a CSV file mapping licenses to their terms.
* Constructs an object licenseTerms of general/existing license terms:
> {

>   "MIT": "Some MIT terms here",

>   "GPL-3.0": "GPL license terms",

>   ...

> }
* Default fallback for licenses or terms not available:
  1. License: 'No License Available'
  2. Terms: 'No Terms Available'

3. **Processing Dependency Information (inputCsvPath)**

* Reads dependency data including license, author, and optional terms.
* Resolves the terms:
  * Uses Terms from the dependency file (generated-license.csv) if present.
  * Falls back to the licenseTerms object from terms.csv if terms is not present.
  * Defaults to 'No Terms Available' if neither is available.

4. **Formatting Output**

Generates formatted text for each dependency:

#####   MIT
#####   --------------
#####   DependencyName
#####  Copyright (c) to AuthorName
#####   License terms here
#####   ===========

Appends each formatted block to an array (outputLines).

5. **Writing Output File**

Writes the combined formatted blocks to a .txt file.
Ensures each section is separated by a =========== delimiter.

#### **Execution Flow**

Command-line arguments are parsed:
node license-formatting.js <input_csv_path> <terms_csv_path> <output_txt_path>

**Edge Cases Handled**

* Missing License, Terms, or Author in either CSV file.
* Complex license strings with multiple licenses.
* Nonexistent input files result in errors.
