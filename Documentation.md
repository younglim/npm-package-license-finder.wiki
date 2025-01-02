#### **Overview**
The current code reads a `package-lock.json` file and processes the dependencies listed in it. It retrieves the license information, homepage URL, author information, and license text (from GitHub if necessary), and then writes this data into a CSV file. The code handles various edge cases such as missing license information and unknown licenses, while also cleaning up temporary files (e.g., tarballs) during the process.

#### **Key Functionalities**

1. **Input and Output Handling**:
   - The program accepts two command-line arguments: 
     1. The path to `package-lock.json` (input).
     2. The path to save the output CSV file.
   - If any of these arguments are missing, the program logs an error and exits.
   
2. **Reading and Parsing `package-lock.json`**:
   - The `package-lock.json` file is read asynchronously and parsed into a JavaScript object.
   - If no dependencies are found in the file, an error message is logged, and the program exits.

3. **Dependency Extraction**:
   - The program extracts the dependencies from the `package-lock.json` file, including:
     - Dependency name
     - License type (if available)
     - Homepage URL (if available)
     - Tarball URL (if available)
     - Author (if available)

4. **License Information Retrieval**:
   - For dependencies with an unknown license, the program queries the npm registry to fetch license metadata.
   - If the homepage points to GitHub, the program attempts to fetch the `LICENSE` file from the repository using the GitHub API (if available).
   - If the license is still unknown after querying npm and GitHub, the program logs the dependency under "UNKNOWN."

5. **Tarball Download and Extraction**:
   - For dependencies with a tarball URL, the program downloads and extracts the tarball to retrieve the `package.json` file. License, homepage, and author data are extracted from this `package.json` file, if available.

6. **CSV Output**:
   - The program generates a CSV file with the following columns:
     - Dependency
     - License
     - Homepage
     - Tarball URL
     - Author
     - License Text (if available)

7. **Error Handling**:
   - The program includes robust error handling for missing files, failed HTTP requests, and other runtime errors. It ensures that appropriate error messages are logged, and the process exits gracefully in case of an issue.

8. **Cleanup**:
   - After extracting the tarball, the program removes the temporary extracted files and tarball to avoid cluttering the system with unnecessary data.

#### **Improvements**

1. **Handling Scoped Packages**:
   - The program now correctly handles scoped packages (e.g., `@scope/package-name`) by removing the scope (`@scope`) and properly handling the package name during processing.
   - This ensures that the package names are sanitized and compatible for output and further processing, such as downloading tarballs or querying the npm registry.

2. **Extracting Author and Homepage from Tarball**:
   - The program now extracts author and homepage information directly from the `package.json` file within the tarball. This is particularly useful for dependencies that might not have this data available in the `package-lock.json` file.
   - If the tarball contains a valid `package.json`, the program looks for the `author` and `homepage` properties and uses them for the CSV output.

3. **GitHub URL Cleanup**:
   - Added logic to clean up GitHub URLs in the homepage field:
     - The `https://github.com` part of the URL is removed.
     - The `#readme` fragment (if present) is also removed.
     - This results in a cleaner format for GitHub repository URLs, suitable for further processing.





#### **Overview of license-formatting.js **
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
> 1. Parentheses and quotation marks.
> 2. Multi-option licenses separated by "OR" or commas.
> 3.Example:
> > Input: "GPL-3.0 OR MIT"
> > Output: GPL-3.0

2. **Loading License Terms (termsCsvPath)**

* Reads a CSV file mapping licenses to their terms.
* Constructs an object licenseTerms of general/existing license terms:
> {
>   "MIT": "Some MIT terms here",
>   "GPL-3.0": "GPL license terms",
>   ...
> }
* Default fallback for licenses or terms not available:
> 1. License: 'No License Available'
> 2. Terms: 'No Terms Available'

3. **Processing Dependency Information (inputCsvPath)**

* Reads dependency data including license, author, and optional terms.
* Resolves the terms:
> * Uses Terms from the dependency file (generated-license.csv) if present.
> * Falls back to the licenseTerms object from terms.csv if terms is not present.
> * Defaults to 'No Terms Available' if neither is available.

4. **Formatting Output**

Generates formatted text for each dependency:
> MIT
> --------------
> DependencyName
> Copyright (c) to AuthorName
> License terms here
> ===========
Appends each formatted block to an array (outputLines).

5. Writing Output File:

Writes the combined formatted blocks to a .txt file.
Ensures each section is separated by a =========== delimiter.

##### **Execution Flow**

Command-line arguments are parsed:
node licensing.js <input_csv_path> <terms_csv_path> <output_txt_path>

** Edge Cases Handled **
* Missing License, Terms, or Author in either CSV file.
* Complex license strings with multiple options or formatting quirks.
* Nonexistent input files result in errors.
