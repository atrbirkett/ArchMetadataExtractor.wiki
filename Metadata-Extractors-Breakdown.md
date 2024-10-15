# Explanation of Folder Tree Production in Scripts

The scripts you provided create structured directory trees based on user input. Below is a detailed breakdown of how each script functions to produce these folder structures.

## 1. Folder Structure Creator Script

### Purpose
To create a predefined folder structure for a project based on user input.

### How It Works
1. **User Input**:
   - The script opens a Tkinter GUI window that prompts the user to enter the top-level folder name.

2. **Directory Structure Definition**:
   - The script defines a nested dictionary called `directory_structure`, which outlines the desired folder hierarchy. This includes subfolders for various project components like `3D_Modelling`, `DATA`, `DOCUMENTS_Records`, and more.

3. **Folder Creation**:
   - When the user selects a location and enters a folder name, the script:
     - Creates the top-level folder in the specified location.
     - Calls the `create_directory_structure` function, which recursively creates all the subfolders defined in the `directory_structure` dictionary.

4. **Completion Message**:
   - Once the folder structure is created, a message is displayed in the GUI to inform the user of the successful creation.

### Example Folder Structure Created:
- `TopLevelFolder`
  - `3D_Modelling`
    - `PROJECT`
      - `PROJECT_LightingAnalysis`
        - `LIGHTINGANALYSIS_ResultsData`
        - `LIGHTINGANALYSIS_ResultsImages`
        - `LIGHTINGANALYSIS_Scenes`
      - `PROJECT_MaterialLibraries`
      - `PROJECT_SceneAssets`
      - `PROJECT_StructuralAnalysis`
  - `DATA`
    - `DATA_Database`
    - `DATA_Geodata`
    - `DATA_Survey`
  - `DOCUMENTS_Records`
  - `DOCUMENTS_Reports`
  - `DRAWINGS_Objects`
  - `PHOTOGRAPHY`

## 2. Project Structure Creator Script

### Purpose
To create a project-specific folder structure based on user-defined names and years.

### How It Works
1. **User Input**:
   - The script prompts the user to enter the project name, project year, survey name, and survey year via a Tkinter GUI.

2. **Project Structure Definition**:
   - It defines a nested dictionary called `project_structure`, which specifies the hierarchy for the project folders based on the input provided.

3. **Folder Creation**:
   - After the user selects a location:
     - The script creates the main project folder, including the project name and year.
     - It then creates subfolders for the survey, data, and other relevant components based on the predefined structure.

4. **Completion Message**:
   - A message is displayed to inform the user of the successful creation of the project folder structure.

### Example Folder Structure Created:
- `ProjectName_2024`
  - `SurveyName_2024`
    - `GEOPHYS_Data`
      - `DATA_Preservation`
      - `DATA_Rasters`
      - `DATA_Working`
    - `GEOPHYS_Documents`
    - `GEOPHYS_Project`

## Conclusion
These scripts effectively facilitate the creation of structured folder trees for projects by leveraging user input through a graphical interface and defining a clear hierarchical structure for folder organisation.


# Metadata Extractors Breakdown

## 1. Project Metadata Extractor

- **Purpose**: To gather and structure project-level metadata.

### How It Works:
1. **Prompt User for Input**:
   - Opens a Tkinter GUI window.
   - Displays fields such as Title, Description, Subject, etc.
   - Each field corresponds to a user input box where text can be entered.

2. **Collect Input**:
   - On clicking 'OK', collects data from each text box and stores it in a dictionary called `project_metadata`.

3. **Return Metadata**:
   - Constructs an XML element `<Project_Level>` containing sub-elements for each field with corresponding user input as text.

### Fields to Collect:
- `Title`
- `Description`
- `Subject`
- `Site_Location`
- `Grid_Refrence`
- `Coverage`
- `Creators`
- `Publisher`
- `Contributors`
- `Project_ID`
- `Dates`
- `Copyright`

---

## 2. Image Metadata Extractor

- **Purpose**: To extract metadata from image files using the Pillow library.

### How It Works:
1. **File Size Calculation**:
   - Uses `os.path.getsize(file_path)` to retrieve the file size in bytes.
   - Converts bytes to megabytes by dividing by (1024 * 1024).

2. **Open Image**:
   - Attempts to open the image file with `Image.open(file_path)`.
   - If successful, extracts the image's width and height.

3. **Determine Bit Depth**:
   - Checks the image mode:
     - If `img.mode` is `'RGB'`, sets `bit_depth` to `24` (8 bits per channel).
     - If `img.mode` is `'L'`, sets `bit_depth` to `8` (grayscale).
     - If neither, sets `bit_depth` to `None`.

4. **Construct Metadata Dictionary**:
   - Populates a dictionary with the following keys:
     - `FILE_TITLE`: Name of the file without the extension.
     - `FILE_PATH`: Full path of the image file.
     - `FILE_DESCRIPTION`: Initially set as an empty string (manual entry required).
     - `FILE_COVERAGE`: Initially set as an empty string (manual entry required).
     - `FILE_PCS`, `FILE_GCS`: Initially set as empty strings for potential projection info.
     - `FILE_KEYWORDS`: Initially an empty string (manual entry required).
     - `FILE_VERSION`: Image format version if available, otherwise an empty string.
     - `FILE_SIZE`: Formatted string indicating size in MB.
     - `FILE_RESOLUTION`: DPI if present in image info, otherwise an empty string.
     - `FILE_DIMENSIONS`: String formatted as `"{width} x {height}px"`.
     - `FILE_COLOUR`: Colour mode of the image (e.g., 'RGB' or 'grayscale').
     - `FILE_BITDEPTH`: Value derived from the image mode.

### Fields Extracted:
- `FILE_TITLE`
- `FILE_PATH`
- `FILE_DESCRIPTION`
- `FILE_COVERAGE`
- `FILE_PCS`
- `FILE_GCS`
- `FILE_KEYWORDS`
- `FILE_VERSION`
- `FILE_SIZE`
- `FILE_RESOLUTION`
- `FILE_DIMENSIONS`
- `FILE_COLOUR`
- `FILE_BITDEPTH`

---

## 3. Other Metadata Extractor

- **Purpose**: To extract metadata from files that do not fall into the image category (e.g., CSV files).

### How It Works:
1. **File Stats**:
   - Uses `os.stat(file_path)` to get the file's statistics.
   - Extracts creation time (`st_ctime`) and modification time (`st_mtime`) and formats them into a readable date string.

2. **Calculate File Size**:
   - Converts file size from bytes to megabytes using `st_size`.

3. **Construct Metadata Dictionary**:
   - Populates a dictionary with keys for file details:
     - `FILE_NAME`: Name of the file without extension.
     - `FILE_PATH`: Full path of the file.
     - `FILE_EXTENSION`: File extension.
     - `FILE_SIZE`: Formatted string for file size in MB.
     - `FILE_CREATED`: Creation date formatted as `'%Y-%m-%d %H:%M:%S'`.
     - `FILE_UPDATED`: Modification date formatted similarly.
     - Other keys initialized as empty strings for manual entry, including:
       - `FILE_SOFTWARE`
       - `FILE_HARDWARE`
       - `FILE_OPSYS`
       - `FILE_KEYWORDS`
       - `FILE_DATES`
       - `FILE_PROJECTID`
       - `FILE_LINKED`
       - `FILE_IDENTIFIER`
       - `FILE_COPYRIGHT`
       - `FILE_PCS`
       - `FILE_GCS`

### Fields Extracted:
- `FILE_NAME`
- `FILE_PATH`
- `FILE_EXTENSION`
- `FILE_SIZE`
- `FILE_CREATED`
- `FILE_UPDATED`
- `FILE_SOFTWARE`
- `FILE_HARDWARE`
- `FILE_OPSYS`
- `FILE_KEYWORDS`
- `FILE_DATES`
- `FILE_PROJECTID`
- `FILE_LINKED`
- `FILE_IDENTIFIER`
- `FILE_COPYRIGHT`
- `FILE_PCS`
- `FILE_GCS`

---

## 4. Geophysics Metadata Extractor

- **Purpose**: To extract metadata specifically from geophysics files (e.g., .xcp, .xgd).

### How It Works:
1. **File Name Check**:
   - Checks if the filename (converted to uppercase) contains the keyword defined by `GEOPHYSICS_COMP_CONDITION`.
   - Additionally, checks if the file extension is in the list of allowed geophysics file types (e.g., `.xcp`, `.xgd`).

2. **Calculate File Size**:
   - Retrieves the file size in bytes and converts it to megabytes.

3. **Construct Metadata Dictionary**:
   - If the checks pass, creates a dictionary with the following keys:
     - `FILE_PATH`: Path of the file.
     - `FILE_NAME`: Name of the file.
     - `FILE_DESCRIPTION`: Initially set as an empty string (manual entry required).
     - `FILE_INSTRUMENT`: Initially an empty string (manual entry required).
     - `FILE_UNITS`: Initially an empty string (manual entry required).
     - `FILE_CENTRAL_COORDINATE`: Initially an empty string (manual entry required).
     - `FILE_NW_COORDINATE`: Initially an empty string (manual entry required).
     - `FILE_SE_COORDINATE`: Initially an empty string (manual entry required).
     - `FILE_COMMENTS`: Initially an empty string (manual entry required).
     - `FILE_1ST_TRAVERSE_DIRECTION`: Initially an empty string (manual entry required).
     - `FILE_METHOD`: Initially an empty string (manual entry required).
     - `FILE_SENSORS`: Initially an empty string (manual entry required).
     - `FILE_DUMMY_VALUE`: Initially an empty string (manual entry required).
     - `FILE_COMPOSITE_SIZE`: Initially an empty string (manual entry required).
     - `FILE_SURVEY_SIZE`: Initially an empty string (manual entry required).
     - `FILE_GRID_SIZE`: Initially an empty string (manual entry required).
     - `FILE_X_INTERVAL`: Initially an empty string (manual entry required).
     - `FILE_Y_INTERVAL`: Initially an empty string (manual entry required).
     - `FILE_SIZE`: Formatted string indicating the size in MB.

### Fields Extracted:
- `FILE_PATH`
- `FILE_NAME`
- `FILE_DESCRIPTION`
- `FILE_INSTRUMENT`
- `FILE_UNITS`
- `FILE_CENTRAL_COORDINATE`
- `FILE_NW_COORDINATE`
- `FILE_SE_COORDINATE`
- `FILE_COMMENTS`
- `FILE_1ST_TRAVERSE_DIRECTION`
- `FILE_METHOD`
- `FILE_SENSORS`
- `FILE_DUMMY_VALUE`
- `FILE_COMPOSITE_SIZE`
- `FILE_SURVEY_SIZE`
- `FILE_GRID_SIZE`
- `FILE_X_INTERVAL`
- `FILE_Y_INTERVAL`
- `FILE_SIZE`

---

## 5. Geospatial Metadata Extractor

- **Purpose**: To extract metadata from geospatial files such as GeoTIFFs and shapefiles.

### How It Works:
1. **File Extension Check**:
   - The extractor checks if the file extension is either `.tif` or `.tiff` to handle GeoTIFF files or `.shp` for shapefiles.

2. **GeoTIFF Metadata Extraction**:
   - If the file is identified as a GeoTIFF:
     - **Open File**: Uses `rasterio.open(file_path)` to open the raster file.
     - **Retrieve Tags**: Calls `src.tags()` to get metadata tags associated with the raster file.
     - **File Size Calculation**: Retrieves the file size using `os.path.getsize(file_path)` and converts it from bytes to megabytes.
     - **Get Associated Files**: Calls the method `get_associated_files(file_path)` to find related files based on the main raster file's name (e.g., .tfw, .prj).
     - **Construct Metadata Dictionary**: Populates a dictionary with the following keys:
       - `FILE_TITLE`: Gets the value from tags; defaults to 'Unknown' if not present.
       - `FILE_NAME`: Name of the file without the extension.
       - `FILE_PATH`: Full path to the file.
       - `FILE_EXTENSION`: File extension (e.g., `.tif`).
       - `FILE_DESCRIPTION`: Description tag from the metadata; defaults to 'Unknown' if not available.
       - `FILE_KEYWORDS`: Keywords from the metadata; defaults to 'Unknown'.
       - `FILE_VERSION`: Version information from the metadata; if not present, defaults to the driver used to read the file.
       - `FILE_SIZE`: Size of the file formatted as a string in MB.
       - `FILE_BANDS`: Number of bands in the raster (obtained using `src.count`).
       - `FILE_CELL_SIZE`: Spatial resolution of the raster (obtained using `src.res`).
       - `FILE_COVERAGE`: Geographical bounds of the raster (obtained using `src.bounds`).
       - `FILE_PCS`: Projected Coordinate System as a string (using `src.crs.to_string()`).
       - `FILE_GCS`: Geographic Coordinate System as EPSG code (using `src.crs.to_epsg()`).
       - `FILE_ASSOCIATED`: Comma-separated string of associated files obtained from `get_associated_files()`.

3. **Shapefile Metadata Extraction**:
   - If the file is identified as a shapefile:
     - **Open File**: Reads the file using `gpd.read_file(file_path)`.
     - **Geometry Type**: Gets the geometry type of the shapefile (e.g., Point, Polygon) using `gdf.geometry.geom_type.unique()[0]`.
     - **Feature Count**: Counts the number of features in the shapefile using `len(gdf)`.
     - **File Creation Date**: Obtains the creation date of the file using `os.path.getctime(file_path)` and formats it as a string.
     - **Coordinate Systems**: Extracts the Projected Coordinate System (PCS) and Geographic Coordinate System (GCS) using `gdf.crs.to_string()` and `gdf.crs.geodetic_crs.to_string()`, respectively.
     - **Associated Files**: Searches for associated files using the name of the shapefile (excluding the extension) to find files that begin with that name in the same directory.
     - **Construct Metadata Dictionary**: Populates a dictionary with keys:
       - `FILE_PROJECTID`: Placeholder for project ID (manual entry required).
       - `FILE_NAME`: Name of the shapefile without the extension.
       - `FILE_PATH`: Directory path of the shapefile.
       - `FILE_EXTENSION`: The file extension (e.g., `.shp`).
       - `FILE_SIZE`: Size of the file in MB.
       - `FILE_DESCRIPTION`: Placeholder for a description (manual entry required).
       - `FILE_GEOMTYPE`: Geometry type derived from the shapefile.
       - `FILE_FEATURE_COUNT`: Number of features present in the shapefile.
       - `FILE_METHOD`: Placeholder for method information (manual entry required).
       - `FILE_DATES`: Creation date of the shapefile.
       - `FILE_COVERAGE`: Placeholder for coverage description (manual entry required).
       - `FILE_PCS`: Projected Coordinate System as a string.
       - `FILE_GCS`: Geographic Coordinate System as a string.
       - `FILE_SCALE`: Placeholder for scale (manual entry required).
       - `FILE_ASSOCIATED`: Comma-separated list of associated files.

### Fields Extracted:
- For **GeoTIFF**:
  - `FILE_TITLE`
  - `FILE_NAME`
  - `FILE_PATH`
  - `FILE_EXTENSION`
  - `FILE_DESCRIPTION`
  - `FILE_KEYWORDS`
  - `FILE_VERSION`
  - `FILE_SIZE`
  - `FILE_BANDS`
  - `FILE_CELL_SIZE`
  - `FILE_COVERAGE`
  - `FILE_PCS`
  - `FILE_GCS`
  - `FILE_ASSOCIATED`
  
- For **Shapefile**:
  - `FILE_PROJECTID`
  - `FILE_NAME`
  - `FILE_PATH`
  - `FILE_EXTENSION`
  - `FILE_SIZE`
  - `FILE_DESCRIPTION`
  - `FILE_GEOMTYPE`
  - `FILE_FEATURE_COUNT`
  - `FILE_METHOD`
  - `FILE_DATES`
  - `FILE_COVERAGE`
  - `FILE_PCS`
  - `FILE_GCS`
  - `FILE_SCALE`
  - `FILE_ASSOCIATED`

---

## 6. Folder Level Metadata Extractor

- **Purpose**: To extract metadata at the folder level, particularly for the "3D_Recording" folder and its subfolders.

### How It Works:
1. **Initialize Metadata Dictionary**:
   - Creates an empty dictionary called `metadata` to store folder-level details.
   - Extracts the folder name using `os.path.basename(folder_path)`.

2. **Populate Metadata**:
   - Updates the dictionary with the following keys, all initially set as empty strings (manual entry required):
     - `FILE_SUBJECT`: Placeholder for keywords related to the subject of the folder.
     - `FILE_ACCURACY`: Placeholder for intended accuracy information.
     - `FILE_COVERAGE`: Placeholder for coverage details of the folder contents.
     - `FILE_PCS`: Placeholder for the Projected Coordinate System (PCS).
     - `PROJECT_RELATIONS`: Placeholder for folder-level relations or references.
     - `PROJECT_LANGUAGE`: Defaults to 'English'.
     - `PROJECT_TYPE`: Placeholder for resource type (e.g., primary data, processed data).
     - `PROJECT_FORMAT`: Placeholder for the format of files within the folder (e.g., AutoCAD, 3D Model).

3. **Process Folder Metadata**:
   - Iterates over all subfolders within the specified starting directory.
   - Specifically looks for the "3D_Recording" folder and processes its subfolders to extract and populate folder-level metadata.

### Fields Extracted:
- `FILE_SUBJECT`
- `FILE_ACCURACY`
- `FILE_COVERAGE`
- `FILE_PCS`
- `PROJECT_RELATIONS`
- `PROJECT_LANGUAGE`
- `PROJECT_TYPE`
- `PROJECT_FORMAT`

---

## 7. Control Point Metadata Extractor

- **Purpose**: To extract metadata from control point files, specifically looking at shapefiles and CSV files.

### How It Works:
1. **Metadata Initialization**:
   - Creates an empty dictionary called `metadata` for storing control point information.
   - Extracts the base name of the file using `os.path.splitext(os.path.basename(file_path))[0]`.

2. **Retrieve Associated Files**:
   - Gathers associated files in the same directory by checking if they start with the same name as the main file.
   - Joins associated file names into a single string called `linked_files`.

3. **File Type Handling**:
   - If the file is a shapefile (`.shp`):
     - Uses `gpd.read_file(file_path)` to load the shapefile data.
     - Extracts the first point's coordinates (X, Y, and optional Z) from the geometry.
     - Populates the `metadata` dictionary with:
       - `CONTL_X`: X coordinate of the first control point.
       - `CONTL_Y`: Y coordinate of the first control point.
       - `CONTL_Z`: Z coordinate if available; otherwise, an empty string.
   - If the file is a CSV (`.csv`):
     - Opens the file using `csv.DictReader()`.
     - Reads through each row to extract X, Y, and Z coordinates.
     - Populates `metadata` with:
       - `CONTL_X`, `CONTL_Y`, `CONTL_Z` as before.

4. **Additional Metadata Fields**:
   - Adds various placeholders for additional details:
     - `CONTL_CX`, `CONTL_CY`, `CONTL_CZ`: Placeholders for covariance values.
     - `CONTL_Location`: Placeholder for a textual description of the location.
     - `FILE_DATES`: Placeholder for date information.
     - `FILE_PROJECTID`: Placeholder for the project ID.
     - `FILE_COVERAGE`: Placeholder for coverage details.
     - `FILE_PCS`: Placeholder for Projected Coordinate System.
     - `FILE_GCS`: Placeholder for Geographic Coordinate System.
     - `FILE_LINKED`: Contains the list of associated files.

### Fields Extracted:
- `CONTL_X`
- `CONTL_Y`
- `CONTL_Z`
- `CONTL_CX`
- `CONTL_CY`
- `CONTL_CZ`
- `CONTL_Location`
- `FILE_DATES`
- `FILE_PROJECTID`
- `FILE_COVERAGE`
- `FILE_PCS`
- `FILE_GCS`
- `FILE_LINKED`
