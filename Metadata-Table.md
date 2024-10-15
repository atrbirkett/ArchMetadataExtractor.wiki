### Project Level Metadata.
| Metadata Element    | File Name           | General Description |
|--------------------|---------------------|---------------------|
| Project Title       | PROJECT_TITLE       | The title (and any alternatives such as site codes) for the dataset. |
| Description         | PROJECT_DESCRIPTION | A brief summary of the main aims and objectives of the research project from which the data collection arose, together with a brief summary description of the content of the dataset. |
| Subject             | PROJECT_SUBJECT     | Keywords for the subject content of the dataset, qualified using controlled terms such as those supplied by the Forum on Information Standards in Heritage (FISH). |
| Coverage            | PROJECT_COVERAGE    | This includes both spatial and temporal coverage. Spatial coverage should include the current and contemporary names of the country, region, county, town, or village, and a standardised reference where possible. Also includes site coordinates and postal code. Temporal coverage includes the dates/period covered by the dataset, using existing thesauri (e.g., FISH Period List). |
| Projection System   | PROJECT_PCS         | The Projected Coordinate System (PCS) used. |
| Coordinate System   | PROJECT_GCS         | The Geographic Coordinate System (GCS) used. |
| Creators            | PROJECT_CREATORS    | Details of the creator(s), compiler(s), funding agencies, or other bodies/individuals responsible for the data collection. Information should include forename, surname, affiliation, address, phone, fax, email, or URL. |
| Publisher           | PROJECT_PUBLISHER   | Details about any organisation that has published the data. |
| Contributors        | PROJECT_CONTRIBUTORS| Other individuals or organisations that have contributed to the resource. |
| Identifiers         | PROJECT_PROJECTID   | Project or reference numbers, or site codes used to identify the dataset. |
| Dates               | PROJECT_DATES       | Dates indicating when the dataset was created, when the archaeological project was conducted, and processing or computerisation dates as appropriate. |
| Copyright           | PROJECT_COPYRIGHT   | The name of the copyright holder for the dataset. If created during employment, the copyright holder is usually the employer. If covered by specific copyright (e.g., Crown copyright), please specify. |

### Raster & Vector File Metadata:
| Metadata Element          | File Name        | General Description |
|---------------------------|------------------|---------------------|
| Title                     | FILE_TITLE       | The title of the image or a suitable caption. |
| Description               | FILE_DESCRIPTION | Description of the image. |
| Coverage                  | FILE_COVERAGE    | Site location and description. The address, or coordinates for the subject and a description of the subject. Coverage should also include any relevant period terms. |
| Projection System         | FILE_PCS         | Projected Coordinate System used. |
| Coordinate System         | FILE_GCS         | Geographic Coordinate System used. |
| Keywords                  | FILE_KEYWORDS    | Keywords e.g., period, site or feature terms. Use suitable thesauri where they exist. |
| File Format and Version    | FILE_VERSION     | e.g., TIFF 6.0. |
| File Size                 | FILE_SIZE        | Size of the file in bytes. |
| Resolution                | FILE_RESOLUTION  | The resolution of the image measured in pixels per inch (ppi). |
| Dimensions                | FILE_DIMENSIONS  | Dimensions of the image in pixels e.g., 400 × 700px. |
| Colour Space              | FILE_COLOUR      | The colour space used in the image e.g., RGB or grayscale. |
| Bit Depth                 | FILE_BITDEPTH    | e.g., 24bit or 8bit. |

### Three-Dimensional Record File Level Metadata.
| Metadata Element    | File Name          | General Description |
|---------------------|--------------------|---------------------|
| Subject             | FILE_SUBJECT        | Keywords for the subject content of the dataset (qualified using e.g., the English Heritage NMR Monument Type Thesaurus or the MDA Object Type Thesaurus). |
| Intended accuracy   | FILE_ACCURACY       | The originally intended accuracy or scale that the survey was to achieve. |
| Coverage            | FILE_COVERAGE       | Site location and description. The address, or coordinates for the subject and a description of the subject. Coverage should also include any relevant period terms. |
| Projection System   | FILE_PCS            | Projected Coordinate System used. |
| Relations           | PROJECT_RELATIONS   | If the data collection was derived from published or unpublished sources, this element should include references to the original material, details of where the sources are held, and how they are identified. Indicate whether the data represents a complete or partial transcription/copy and the methodology used for digitisation. Include full references to any publications about or based on the data collection. |
| Language            | PROJECT_LANGUAGE    | Indication of which language(s) the dataset is in (e.g., English, French, Spanish). |
| Resource Type       | PROJECT_TYPE        | Whether the dataset is best described as primary data, processed data, an interpretation of data, or a final report. |
| Format              | PROJECT_FORMAT      | The formats the data within the project is saved in (e.g., WordPerfect 5.1, HTML, AutoCAD). |

### General File Level Metadata:
| Metadata Element       | File Name          | General Description |
|------------------------|--------------------|---------------------|
| File Name              | FILE_NAME          | The name of the file, e.g., report.doc. |
| File Format            | FILE_FORMAT        | The file format, e.g., PDF/A, Open Office Document, or .csv. |
| File Path              | FILE_PATH          | The full path to the file. |
| File Extension         | FILE_EXTENSION     | The file format extension, e.g., .shp, .tif, .csv. |
| File Size              | FILE_SIZE          | The size of the file in MB. |
| File Location          | FILE_LOCATION      | The directory and filename, e.g., /adsdata/cottam_ba/jpg/fwking_plan.jpg. |
| Date Created           | FILE_CREATED       | The date when the file was created. |
| Date Updated           | FILE_UPDATED       | The date when the file was last updated. |
| Software Name          | FILE_SOFTWARE      | The software used to create the file, e.g., Microsoft Word 2007. |
| Hardware Used          | FILE_HARDWARE      | The hardware used to create the file, especially significant for survey equipment like laser scanners or GPS devices. |
| Operating System Used  | FILE_OPSYS         | The operating system under which the file was made, e.g., Windows XP, Mac OS X 10.5. |
| Keywords               | FILE_KEYWORDS      | Keywords such as period, site, or feature terms. Use suitable thesauri where they exist. |
| Dates                  | FILE_DATES         | Dates indicating when the dataset was created, the archaeological project was carried out, processing dates, or computerisation dates. |
| Identifiers            | FILE_PROJECTID     | Project or reference numbers or site codes used to identify the dataset. |
| Linked Files           | FILE_LINKED        | This element should be used to highlight relationships between files. |
| Identifier Type        | FILE_IDENTIFIER    | Whether the file is a source file or derived from another. |
| Copyright              | FILE_COPYRIGHT     | Details of copyright or other rights and holder details. |
| Coordinate System      | FILE_GCS           | The Geographic Coordinate System used (if applicable). |
| Projection System      | FILE_PCS           | The Projected Coordinate System used (if applicable). |

### Three-Dimensional Record Control Point Metadata
| Metadata Element       | File Name          | General Description |
|------------------------|--------------------|---------------------|
| Coordinates            | CONTL_X, CONTL_Y, CONTL_Z | List the three-dimensional coordinates for each control point. |
| Covariance             | CONTL_CX, CONTL_CY, CONTL_CZ | Provide full correlation if available (from survey adjustment or GPS baseline solution), otherwise provide estimated standard deviation or variance of each coordinate. |
| Location               | CONTL_Location     | Textual description of location. |
| Dates                  | FILE_DATES         | Dates indicating when the dataset was created, when the archaeological project was carried out, processing dates, or computerisation dates as appropriate. |
| Identifiers            | FILE_PROJECTID     | Project or reference numbers or site codes used to identify the dataset. |
| Coverage               | FILE_COVERAGE      | Site location and description. The address, or coordinates for the subject and a description of the subject. Coverage should also include any relevant period terms. |
| Projection System      | FILE_PCS           | Projected Coordinate System used. |
| Coordinate System      | FILE_GCS           | Geographic Coordinate System used. |
| Linked Files           | FILE_LINKED        | This element should be used to highlight relationships between files. |

### Geographical Information System File Metadata.
| Metadata Element        | File Name          | General Description |
|-------------------------|--------------------|---------------------|
| FILE_PROJECTID           | FILE_PROJECTID     | Project or reference numbers or site codes used to identify the dataset. |
| FILE_NAME               | FILE_NAME          | The name of the shapefile (without extension). |
| FILE_PATH               | FILE_PATH          | The full path to the shapefile. |
| FILE_EXTENSION          | FILE_EXTENSION     | The file format extension, e.g., .shp. |
| FILE_SIZE               | FILE_SIZE          | The size of the file in MB. |
| FILE_DESCRIPTION        | FILE_DESCRIPTION   | A description of the shapefile data. |
| FILE_GEOMTYPE           | FILE_GEOMTYPE      | The type of geometry used in the shapefile, e.g., Point, Polygon, etc. |
| FILE_SCALE              | FILE_SCALE         | Scale/resolution of data capture, e.g., 1:1250. |
| FILE_METHOD             | FILE_METHOD        | Method of original data capture, e.g., Total Station Survey. |
| FILE_DATES              | FILE_DATES         | Dates indicating when the dataset was created. |
| FILE_FEATURE_COUNT      | FILE_FEATURE_COUNT | The number of features in the shapefile. |
| FILE_COVERAGE           | FILE_COVERAGE      | The bounding coordinates of the dataset. |
| FILE_PCS                | FILE_PCS           | The Projected Coordinate System used. |
| FILE_GCS                | FILE_GCS           | The Geographic Coordinate System used. |
| FILE_ASSOCIATED         | FILE_ASSOCIATED    | List of associated files for the shapefile (e.g., .shx, .dbf). |

### Geographical Information System Raster File
| Metadata Element        | File Name          | General Description |
|-------------------------|--------------------|---------------------|
| FILE_TITLE              | FILE_TITLE         | The title of the raster file or a suitable caption. |
| FILE_NAME               | FILE_NAME          | The name of the raster file (without extension). |
| FILE_PATH               | FILE_PATH          | The full path to the raster file. |
| FILE_EXTENSION          | FILE_EXTENSION     | The file format extension, e.g., .tif, .tiff. |
| FILE_SIZE               | FILE_SIZE          | The size of the file in MB. |
| FILE_DESCRIPTION        | FILE_DESCRIPTION   | A description of the raster data. |
| FILE_KEYWORDS           | FILE_KEYWORDS      | Keywords for the raster file (e.g., period, site, or feature terms). |
| FILE_VERSION            | FILE_VERSION       | The version or driver of the file, e.g., TIFF 6.0. |
| FILE_BANDS              | FILE_BANDS         | The number of raster bands in the file. |
| FILE_CELL_SIZE          | FILE_CELL_SIZE     | The size of the raster cells (resolution). |
| FILE_COVERAGE           | FILE_COVERAGE      | The bounding coordinates of the dataset. |
| FILE_PCS                | FILE_PCS           | The Projected Coordinate System used. |
| FILE_GCS                | FILE_GCS           | The Geographic Coordinate System used. |


### Three-Dimensional Model File Metadata.
| Metadata Element       | File Name          | General Description |
|------------------------|--------------------|---------------------|
| Number of Vertices      | FILE_VERT          | The number of vertices (points) in the model. |
| Number of Polygons      | FILE_POLY          | The number of triangles or polygons in the model. |
| Geometry Type           | FILE_GEOMTYPE      | The type of geometry used within the model (wire frame, parametric, etc., if applicable). |
| Scale                   | FILE_UNITSCALE     | What scale is represented by 1 unit. |
| Coverage                | FILE_COVERAGE      | Site location and description. The address, or coordinates for the subject and a description of the subject. Coverage should also include any relevant period terms. |
| Projection System       | FILE_PCS           | Projected Coordinate System used. |
| Layers                  | FILE_LAYERS        | Does the model use layers? How many? |
| Colour and Texture      | FILE_TEXTURES      | Does the model contain colour or texture information? How is this stored? If raster texture files are used, they must be archived separately. |
| Material                | FILE_MATERIAL      | Information about the material properties of the model and whether they match the physical properties of the actual object. |
| Light Source(s)         | FILE_LIGHT         | Number and accuracy of light sources used in the model. |
| Coordinate System       | FILE_GCS           | Geographic Coordinate System used. |
| Basic, Technical, or Extended | FILE_TYPE     | Is the model the master model produced just after raw data processing, or is it a derived model produced from the master (e.g., after hole filling, simplification, smoothing, etc.)? |
| Level of Detail         | FILE_LOD           | How detailed is the model, what is the resolution of the scan. |

### Geophysics Files Metadata
| Metadata Element             | File Name          | General Description |
|------------------------------|--------------------|---------------------|
| File Name                    | FILE_NAME          | The name of the geophysics file. |
| Path                         | FILE_PATH          | The full path to the geophysics file. |
| Description                  | FILE_DESCRIPTION   | A description of the file (placeholder for manual entry). |
| Instrument                   | FILE_INSTRUMENT    | The instrument used to collect the data (placeholder for manual entry). |
| Units                        | FILE_UNITS         | The units of measurement used in the data (placeholder for manual entry). |
| Central Coordinate            | FILE_CENTRAL_COORDINATE | The central coordinate of the survey area (placeholder for manual entry). |
| NW Coordinate                 | FILE_NW_COORDINATE | The northwest coordinate of the survey area (placeholder for manual entry). |
| SE Coordinate                 | FILE_SE_COORDINATE | The southeast coordinate of the survey area (placeholder for manual entry). |
| Comments                     | FILE_COMMENTS      | Any additional comments about the file (placeholder for manual entry). |
| Direction of 1st Traverse     | FILE_1ST_TRAVERSE  | The direction of the first traverse in the survey (placeholder for manual entry). |
| Collection Method             | FILE_METHOD        | The method used for data collection (placeholder for manual entry). |
| Sensors                      | FILE_SENSORS       | Details of the sensors used during the survey (placeholder for manual entry). |
| Dummy Value                  | FILE_DUMMY_VALUE   | Dummy values used in the data (placeholder for manual entry). |
| Composite Size               | FILE_COMPOSITE_SIZE| The size of the composite image file, if applicable (placeholder for manual entry). |
| Survey Size                  | FILE_SURVEY_SIZE   | The overall size of the survey area (placeholder for manual entry). |
| Grid Size                    | FILE_GRID_SIZE     | The size of the grid used in the survey (placeholder for manual entry). |
| X Interval                   | FILE_X_INTERVAL    | The interval in the X direction between data points (placeholder for manual entry). |
| Y Interval                   | FILE_Y_INTERVAL    | The interval in the Y direction between data points (placeholder for manual entry). |
| File Size                    | FILE_SIZE          | The size of the file in MB. |
