# Design Specification - MORPC Insights Tileset Package

Prepared by: Mid-Ohio Regional Planning Commission Data Team

Revision Date: 2026-09-21

## Introduction

The MORPC Insights Platform (hereafter referred to as "Insights") is a web application that displays a set of "tiles" for a selected Central Ohio, each of which consists of a data visualization, headline describing the key takeaway from the visualization, brief expert commentary that elaborates on the headline, and links to sources for additional information.  Users may choose to view tiles for the region as a whole, each of the counties in the MORPC 15-county region, and each of MORPC's member communities (cities, villages, and townships). The visualizations are unique for all geographies, however the headline and commentary may be generic for community-level data elements.  

In some cases, a collection of similar tiles are produced for many geographies from the same underlying dataset.  This collection is known as a tileset. The term "Tileset Package" refers to the minimum set of artifacts required to produce a tileset and display it in Insights.  It is structured in a standard way to facilitate inclusion of data from multiple parties and to streamline the handoff of data from external parties to MORPC.  The package includes data, data descriptions (metadata), and process descriptions.  It may also include other artifacts intended to allow interested parties to more easily reproduce the process or to understand and/or present the data as the provider intended.  This document describes the mandatory and optional contents that comprise a Tileset Package.  Although the concept of such a package may be useful more broadly, this specification is tailored for use with the Insights platform and includes some elements and constraints that are relevant only in that context.  

A Tileset Package is essentially a composite of two simpler packages, namely a "Data Package" and a "Presentation Package".  A Data Package (as used in the context of MORPC Insights) consists of those parts of the Tileset Package which are related to the underlying raw data, including the data itself and file-level and field-level metadata.  A Presentation Presentation package consists of those parts of the the Tileset Package which are required to present the data in the platform, including figures (visualizations), headlines, commentary, links to relevant resources, and some platform-level metadata. Although it is possible to build a Tileset Package from scratch rather than assembling it from an existing Data Package and Presentation Package, this is not recommended. Separating the data from the presentation of the data embraces the best pratice of [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) and allows for different aspects of a tileset to be "owned" by different parties.  For example, the Data Package might be prepared by a partner organization whose expertise is focused on the production of the data while the Presentation Package might be prepared by a MORPC subject matter expert who can more effectively comment on the interpretation of the data and how it might affect stakeholders in the region.  Meanwhile a MORPC data expert may assemble a Tileset Package from the Data Package and Presentation Package and publish the resulting tileset in Insights. This document includes the specifications for Data Packages and Presentation packages.

This document describes the mandatory and optional components of Tileset Packages, Data Packages, and Presentation Packages and how those packages must be structured.  A set of tools has been developed to aid contributors in all steps of the tileset preparation process.  Those tools are described in a separate document called the "MORPC Insights Tileset Owner's Manual".  A link to this document is provided in the "Related Resources" section.

## Related Resources

  - [MORPC Insights Platform](https://morpc.org/insights) - The MORPC Insights platform itself. Note that it is sometimes necessary to enter the address as www.morpc.org rather than morpc.org.
  - [MORPC Insights System Diagram](https://github.com/morpc/morpc-insights/blob/main/doc/System%20diagram.drawio) - A diagram showing the components of the data pipeline for the MORPC Insights platform. The linked version is the original in [draw.io](https://www.drawio.com/) format. There is a PDF version in the same folder in GitHub.
  - [MORPC Insights Tileset Catalog]() LINK TBD
  - [MORPC Insights Tileset Catalog schema]() LINK TBD
  - [MORPC Insights Tileset Owner's Manual](https://github.com/morpc/morpc-insights/blob/main/doc/MORPC%20Insights%20Tileset%20Owners%20Manual.md) - This document describes the steps required and the assistive tools available to prepare a tileset for inclusion in the Insights platform.
  - [Insights Tileset Package Model Implementation](https://github.com/morpc/morpc-insights/tree/main/templates/model_tileset_package) - This GitHub repository represents a complete (if simple) Tileset Package. Its content is intended for use as a starting point when creating a new tileset.
  - [Insights Data Package Model Implementation](https://github.com/morpc/morpc-insights/tree/main/templates/model_data_package) - This GitHub repository represents a complete (if simple) Data Package. Its content is intended for use as a starting point when creating a new tileset.
  - [Insights Presentation Package Model Implementation](https://github.com/morpc/morpc-insights/tree/main/templates/model_presentation_package) - This GitHub repository represents a complete (if simple) Presentation Package. Its content is intended for use as a starting point when creating a new tileset.
  - [Frictionless Data Package specification](https://datapackage.org/standard/data-package/) - The specification that describes how to create a Frictionless Data Package (i.e. package-level metadata). Insights packages (tileset, data, and presentation) are all extensions of Frictionless Data Package.
  - [Frictionless Data Resource specification](https://datapackage.org/standard/data-resource/) - The specification that describes how to create a Frictionless Data Resource description (i.e. file-level metadata). An Insights Tileset Package must include descriptors for several resources.
  - [Frictionless Table Schema specification](https://datapackage.org/standard/table-schema/) - The specification that describes how to create a Frictionless Table Schema file (i.e. field-level metadata). The main data table in an Insights Data Package must be accompanied by a schema.
  - [GitHub Markdown syntax description](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) - Instructions for creating formatted content using GitHub Markdown syntax. This is the syntax used for the content of the README.md file included in the Tileset Package. The content and formatting is captured as plain text, but formatting is displayed when the file is rendered by GitHub or other Markdown viewers.
  - Catalog schema
  - Commentary schema
  
## Tileset Package Specification
### Tileset Package content overview

A Tileset Package may include the components indicated in the list below.  Some components are mandatory (indicated by asterisks), and some are optional.  If the component is mandatory, it must be included and must comply with one of the specified formats.  If the component is not mandatory, the specified formats are recommendations only. Select mandatory contents have pre-defined file paths as indicated.  Files with these exact names must exist in the indicated location. Each of the components is described in more detail in the next section.

  - Insights Tileset Package descriptor* (`tileset.package.yaml`)
  - README file* (`README.md`)
  - Maintainer Guide* (`MAINTAINER.md`)
  - Catalog spreadsheet* (`catalog.xlsx`)
  - Output dataset(s)* (in `output_data` directory)
  - Process description(s)*
  - Input dataset(s) (in `input_data` directory)
  - Figures (in `figures` directory)
  - Miscellaneous content

### Tileset Package content details
#### Insights Tileset Package descriptor (required)

This file includes a list of the resources (files) included in the package, metadata about the resources, and metadata about the tileset to be displayed on the tiles in the platform.  

  - Required: Yes
  - Path: tileset.package.yaml
  - Format: Frictionless Data Package with custom metadata
  - Must include the following properties:
    - "resources" - a list of Frictionless Data Resource objects.  The following resources must be included in the list. These are described below, along with other optional resources. 
	  - "readme"
	  - "maintainer"
	  - "output"
	  - "process"
	  - "catalog"
	- "name" - a "slug" (short hyphen-delimited lowercase string) that uniquely identifies this tileset (e.g. "insights-pop"). Not necessarily used elsewhere, but often used for the repository name when the tileset is stored in GitHub.
	- "title" - a short, human-readable title for the tileset.  Not necessarily used elsewhere, but could be used for the title in the README.
	- "description" - a brief description of the tileset which summarizes the purpose of the tileset. Not necessarily used elsewhere, but could be used in the README.
	- "version" - a short string that uniquely identifies this version of the Tileset Package. Typically the date in YYYY.mm.dd format.
	- "contributors" - a list of dictionaries describing the individuals and organizations that contributed to the tileset. Must include at least one item. Only the first item will be used to populate information on the published tiles. The first dictionary must include the following keys:
	  - "title" - The name of an individual or team
	  - "organization" - The name of the organization for whom the individual or team works
	  - "email" - The email at which the individual/team/organization can be reached.
	- "custom" - a set of custom properties which are not defined in the Frictionless spec but which are used in the preparation of the tileset.
	  - "_vintage" - an integer or string representing the period that best describes this tileset release. Often simply the four-digit year that the tileset was released
      - "_updateInterval" - a string that describes how frequently the tileset will be updated. Often "annually" is used. This will appear on the tile in the form "updated X" where X is the update interval.
	  - "_techDetailsUrl" - a URL that takes the user to a web page where they can get more of the technical details about the tileset and its construction. Typically this URL will point to a GitHub repository dedicated to the tileset.
      - "_moreContextUrl" - a URL that takes the user to a web page where they can get additional contextual information about the subject matter represented by the data, perhaps including extended commentary, visualizations of related data, or links to related resources.
					  
#### Output data elements (required)

The Tileset Package MUST include one output data element. It MAY include additional data elements which provide additional context for the primary data, however this is uncommon. Additional data elements will not be displayed on the tiles, but may be included in the target data product linked by the "DataProductURL" field in the catalog (see below) or may be included in the resource linked via "_moreContextUrl" in the Tileset Package descriptor, as described above.

The primary output data is typically a table or spatial dataset.  Typically tables are stored in CSV format and spatial datasets are stored in GeoPackage format, however this is not a hard requirement. When choosing a format, consideration should be given to ensure the data is usable to the expected audience. Uncommon and proprietary formats should be avoided when possible.

Primary output data is subject to the following requirements:
  - MUST be located in the `./output_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "output".
  - MUST be accompanied by a schema in Fritionless Table Schema format. The schema MUST be provided as a standalone YAML file and the file MUST be referenced in the resource descriptor.  

If they are included, other output data is subject to the following requirements:
  - MUST be located in the `./output_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST include "output" (e.g. "output_secondary"), however it cannot be "output" exactly (this is reserved for the primary output).
  - SHOULD be accompanied by a schema in Fritionless Table Schema format. If included, the schema MUST be provided as a standalone file in YAML format and the file MUST be referenced in the resource descriptor.  

Any output MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding data file. A common way of doing this is to use the same basename as the data file, but change the extension to ".resource.yaml" (e.g. the resource file for "mydata.csv" would be called "mydata.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Tileset Package descriptor file.

#### Process descriptions (required)

The Tileset Package MUST include one document which describes the output data, the input data, and the processes by which the input data is transformed into the output data. The package MAY include additional documents for this purpose, as needed.

The following requirements apply to the primary process document:
  - MUST be located in the root directory of the tileset package
  - MAY use any valid filename
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "process".
  - MUST be human-readable and SHOULD be machine-readable. Liberally-commented Jupyter notebooks are a common way of ensuring both human and machine readability, however other formats are also acceptable.
  - If additional process documents are included, each one MUST be referenced in the primary process document.

If they are included, the following requirements apply to additional process documents:
  - MUST be located in the root directory of the tileset pack"TileID", "TilesetID", age
  - MAY use any valid filename
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST include "process" (e.g. "process_secondary"), however it cannot be "process" exactly (this is reserved for the primary process document).
  - SHOULD be human-readable and SHOULD be machine-readable. Liberally-commented Jupyter notebooks are a common way of ensuring both human and machine readability, however other formats are also acceptable.
  - MUST reference the primary process document.

#### Catalog spreadsheet (required)

The Tileset Package MUST include a catalog spreadsheet which identifies the tiles to be included in the Insights platform and which provides information to be included on those tiles.

The catalog spreadsheet is subject to the following requirements:
  - MUST be located in the root directory of the tileset package
  - MUST be called "catalog.xlsx"
  - MUST be in Microsoft Excel format
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "catalog".
  - MUST comply with the schema for the MORPC Insights Tileset Catalog (see "Related Resources" section)
  - MUST include a record for each tile to be displayed in the Insights platform. Each record corresponds to a geography.
  - All records must have values for the following fields: GeographyType, GeographyName, Headline, Commentary, ThumbnailURL, Contributor, Vintage, UpdateInterval, DataProductURL
  
Note: The "TileID", "TilesetID", "Category", and "ShareURL" fields must exist in the Tileset Package Catalog but need not be populated. These fields will be populated by a downstream process and any existing values will be overwritten.
  
#### Input data elements (optional)

The Tileset Package MAY include one or more input data elements. These are the data from which the output data element(s) were produced in accordance with the specified processes.  Although it is not strictly necessary to include input data, including them improves understanding and reproducibility of the output.

If they are included input data elements are subject to the following requirements:
  - MUST be located in the `./input_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST include "input". One resource MAY be called "input" exactly as this resource name is not reserved.
  - SHOULD be accompanied by a schema in Fritionless Table Schema format. If included, the schema MUST be provided as a standalone file in YAML format and the file MUST be referenced in the resource descriptor.  

Any input MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding data file. A common way of doing this is to use the same basename as the data file, but change the extension to ".resource.yaml" (e.g. the resource file for "mydata.csv" would be called "mydata.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Tileset Package descriptor file.

#### Miscellaneous content (optional)

The Tileset Package MAY include one or more miscellaneous elements. These could include any information that is helpful to understand the tileset data or processes, or the subject matter described by the tileset. Typically these would be documents or figures of some sort.  They could be ancillary data or metadata that is not related to the processes described in the included process documentation.

If they are included, miscellaneous elements are subject to the following requirements:
  - MUST be located in the `./misc` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST NOT include any of the words reserved for other resources (e.g. "readme", "maintainer", "output", "input", "process", "catalog") but otherwise may use any valid resource name.  

Any miscellaneous element MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding file. A common way of doing this is to use the same basename as the file, but change the extension to ".resource.yaml" (e.g. the resource file for "misc.pdf" would be called "misc.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Tileset Package descriptor file.

## Data Package Specification
### Data Package content overview

A Data Package may include the components indicated in the list below.  Some components are mandatory (indicated by asterisks), and some are optional.  If the component is mandatory, it must be included and must comply with one of the specified formats.  If the component is not mandatory, the specified formats are recommendations only. Select mandatory contents have pre-defined file paths as indicated.  Files with these exact names must exist in the indicated location. Each of the components is described in more detail in the next section.

  - Insights Data Package descriptor* (`data.package.yaml`)
  - Output dataset(s)* (in `output_data` directory)
  - Process description(s)*
  - Input dataset(s) (in `input_data` directory)
  - Miscellaneous content

### Data Package content details

#### Insights Data Package descriptor (required)

This file includes a list of the resources (files) included in the package, metadata about the resources, and metadata about the data to be displayed on the tiles in the platform.  

  - Required: Yes
  - Path: data.package.yaml
  - Format: Frictionless Data Package with custom metadata
  - Must include the following properties:
    - "resources" - a list of Frictionless Data Resource objects.  The following resources must be included in the list. These are described below, along with other optional resources. 
	  - "output"
	  - "process"
	- "name" - a "slug" (short hyphen-delimited lowercase string) that uniquely identifies this as a data package and identifies the associated tileset (e.g. "insights-pop-data").
	- "title" - a short, human-readable title that identifies this as a data package and identifies the associated tileset.  
	- "description" - a brief description of the tileset which summarizes the data.
	- "version" - a short string that uniquely identifies this version of the Data Package. Typically the date in YYYY.mm.dd format.
	- "contributors" - a list of dictionaries describing the individuals and organizations that contributed to the Data Package. Must include at least one item. Only the first item will be used to populate information on the published tiles, but the remainder will be included in the Tileset Package descriptor. The first dictionary must include the following keys:
	  - "title" - The name of an individual or team
	  - "organization" - The name of the organization for whom the individual or team works
	  - "email" - The email at which the individual/team/organization can be reached.
	- "custom" - a set of custom properties which are not defined in the Frictionless spec but which are used in the preparation of the tileset.
	  - "_vintage" - an integer or string representing the period that best describes this Data Package release. Often simply the four-digit year that the Data Package was released. The `morpc.insights.assemble_tileset_package()` function will use this as the vintage for the tileset if the user does not provide a different vintage.
      - "_updateInterval" - a string that describes how frequently the Data Package will be updated. Often "annually" is used. This will appear on the tile in the form "updated X" where X is the update interval. The `morpc.insights.assemble_tileset_package()` function will use this as the update interval for the tileset if the user does not provide a different description.
	  - "_techDetailsUrl" - a URL that takes the user to a web page where they can get more of the technical details about the Data Package and its construction. Typically this URL will point to a GitHub repository dedicated to the tileset.
					  
#### Output data elements (required)

The Data Package MUST include one output data element. It MAY include additional data elements which provide additional context for the primary data, however this is uncommon. Additional data elements will not be displayed on the tiles, but may be included in the target data product linked by the "DataProductURL" field in the catalog or may be included in the resource linked via "_moreContextUrl" in the Tileset Package descriptor, as described above.

The primary output data is typically a table or spatial dataset.  Typically tables are stored in CSV format and spatial datasets are stored in GeoPackage format, however this is not a hard requirement. When choosing a format, consideration should be given to ensure the data is usable to the expected audience. Uncommon and proprietary formats should be avoided when possible.

Primary output data is subject to the following requirements:
  - MUST be located in the `./output_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "output".
  - MUST be accompanied by a schema in Fritionless Table Schema format. The schema MUST be provided as a standalone YAML file and the file MUST be referenced in the resource descriptor.  

If they are included, other output data is subject to the following requirements:
  - MUST be located in the `./output_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Data Package descriptor (described above). The name of the resource MUST include "output" (e.g. "output_secondary"), however it cannot be "output" exactly (this is reserved for the primary output).
  - SHOULD be accompanied by a schema in Fritionless Table Schema format. If included, the schema MUST be provided as a standalone file in YAML format and the file MUST be referenced in the resource descriptor.  

Any output MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding data file. A common way of doing this is to use the same basename as the data file, but change the extension to ".resource.yaml" (e.g. the resource file for "mydata.csv" would be called "mydata.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Data Package descriptor file.

#### Process descriptions (required)

The Tileset Package MUST include one document which describes the output data, the input data, and the processes by which the input data is transformed into the output data. The package MAY include additional documents for this purpose, as needed.

The following requirements apply to the primary process document:
  - MUST be located in the root directory of the tileset package
  - MAY use any valid filename
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "process".
  - MUST be human-readable and SHOULD be machine-readable. Liberally-commented Jupyter notebooks are a common way of ensuring both human and machine readability, however other formats are also acceptable.
  - If additional process documents are included, each one MUST be referenced in the primary process document.

If they are included, the following requirements apply to additional process documents:
  - MUST be located in the root directory of the tileset pack"TileID", "TilesetID", age
  - MAY use any valid filename
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST include "process" (e.g. "process_secondary"), however it cannot be "process" exactly (this is reserved for the primary process document).
  - SHOULD be human-readable and SHOULD be machine-readable. Liberally-commented Jupyter notebooks are a common way of ensuring both human and machine readability, however other formats are also acceptable.
  - MUST reference the primary process document.

#### Catalog spreadsheet (required)

The Tileset Package MUST include a catalog spreadsheet which identifies the tiles to be included in the Insights platform and which provides information to be included on those tiles.

The catalog spreadsheet is subject to the following requirements:
  - MUST be located in the root directory of the tileset package
  - MUST be called "catalog.xlsx"
  - MUST be in Microsoft Excel format
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST be "catalog".
  - MUST comply with the schema for the MORPC Insights Tileset Catalog (see "Related Resources" section)
  - MUST include a record for each tile to be displayed in the Insights platform. Each record corresponds to a geography.
  - All records must have values for the following fields: GeographyType, GeographyName, Headline, Commentary, ThumbnailURL, Contributor, Vintage, UpdateInterval, DataProductURL
  
Note: The "TileID", "TilesetID", "Category", and "ShareURL" fields must exist in the Tileset Package Catalog but need not be populated. These fields will be populated by a downstream process and any existing values will be overwritten.
  
#### Input data elements (optional)

The Data Package MAY include one or more input data elements. These are the data from which the output data element(s) were produced in accordance with the specified processes.  Although it is not strictly necessary to include input data, including them improves understanding and reproducibility of the output.

If they are included input data elements are subject to the following requirements:
  - MUST be located in the `./input_data` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Tileset Package descriptor (described above). The name of the resource MUST include "input". One resource MAY be called "input" exactly as this resource name is not reserved.
  - SHOULD be accompanied by a schema in Fritionless Table Schema format. If included, the schema MUST be provided as a standalone file in YAML format and the file MUST be referenced in the resource descriptor.  

Any input MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding data file. A common way of doing this is to use the same basename as the data file, but change the extension to ".resource.yaml" (e.g. the resource file for "mydata.csv" would be called "mydata.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Data Package descriptor file.

#### Miscellaneous content (optional)

The Data Package MAY include one or more miscellaneous elements. These could include any information that is helpful to understand the tileset data or processes, or the subject matter described by the tileset. Typically these would be documents or figures of some sort.  They could be ancillary data or metadata that is not related to the processes described in the included process documentation.

If they are included, miscellaneous elements are subject to the following requirements:
  - MUST be located in the `./misc` directory
  - MAY use any valid filename, however consideration should be given to interoperability and machine readability
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Data Package descriptor (described above). The name of the resource MUST NOT include any of the words reserved for other resources (e.g.  "output", "input", or "process") but otherwise may use any valid resource name.  

Any miscellaneous element MAY be accompanied by a standalone Frictionless Data Resource file in YAML format. If a resource file is included, it SHOULD be named in such a way that clearly associates it with the corresponding file. A common way of doing this is to use the same basename as the file, but change the extension to ".resource.yaml" (e.g. the resource file for "misc.pdf" would be called "misc.resource.yaml"). If included, the content of the resource file MUST be identical to the equivalent descriptor in the Data Package descriptor file.


## Presentation Package Specification
### Presentation Package content overview

A Presentation Package may include the components indicated in the list below.  Some components are mandatory (indicated by asterisks), and some are optional.  If the component is mandatory, it must be included and must comply with one of the specified formats.  If the component is not mandatory, the specified formats are recommendations only. Select mandatory contents have pre-defined file paths as indicated.  Files with these exact names must exist in the indicated location. Each of the components is described in more detail in the next section.

  - Insights Presentation Package descriptor* (`presentation.package.yaml`)
  - Commentary spreadsheet* (`./input_data/commentary.xlsx`)
  - Thumbnail image collection (in `figures` directory)
  - Miscellaneous content

### Presentation Package content details
#### Insights Presentation Package descriptor (required)

This file includes a list of the resources (files) included in the package, metadata about the resources, and metadata about the tileset to be inherited by the Tileset Package.  

  - Required: Yes
  - Path: presentation.package.yaml
  - Format: Frictionless Data Package with custom metadata
  - MUST include the following properties:
    - "resources" - a list of Frictionless Data Resource objects.  The following resources MUST be included in the list:
	  - "commentary"
	- "name" - a "slug" (short hyphen-delimited lowercase string) that uniquely identifies this as a presentation package and identifies the associated tileset (e.g. "insights-pop-presentation").
	- "title" - a short, human-readable title that identifies this as a presentation package and identifies the associated tileset.  
	- "description" - a brief description of the tileset which summarizes the purpose of the tileset. The `morpc.insights.assemble_tileset_package()` function will use this as the description for the tileset if the user does not provide a different description. In that case, this description would also be used in the README.
	- "version" - a short string that uniquely identifies this version of the Presentation Package. Typically the date in YYYY.mm.dd format.
	- "contributors" - a list of dictionaries describing the individuals and organizations that contributed to the Presentation Package. Typically the Presentation Package contributors will not be shown on the tile, but they will be included in the Tileset Package descriptor. Each dictionary MUST include the following keys:
	  - "title" - The name of an individual or team
	  - "organization" - The name of the organization for whom the individual or team works
	  - "email" - The email at which the individual/team/organization can be reached.
	- "custom" - a set of custom properties which are not defined in the Frictionless spec but which are used in the preparation of the tileset.
	  - "_visualizationSpec" - Describes how to obtain thumbnail visualizations for all tiles. MUST be one of the following. More information is available in the "Visualization Specification" section below.
	    - "useProvided" - The visualizations at the URLs provided in the ThumbnailURL field in the catalog will be used as-is.
		- visualizationSpec object - This is a YAML object that includes the details needed to construct the set of visualizations from the data.  Typically, construction of the images would be done automatically using the tools in the morpc.insights Python module, however it could be done manually instead. 
	  - "_visualizationSpecOverride" - This is a YAML object in which each key is the unique identifier for a geography (i.e. a primary key values from the tileset data) and each associated value is a valid value for "_visualizationSpec" as described above. For each included geography, the generic "_visualizationSpec" will be overridden and the one provided here will be used instead. This allows the tileset maintainer to handle special visualization cases, for example to deal with extreme scale differences or to incorporate custom annotations.  Set to null if no overrides are required.
      - "_moreContextUrl" - a URL that takes the user to a web page where they can get additional contextual information about the subject matter represented by the data, perhaps including extended commentary, visualizations of related data, or links to related resources.

#### Commentary spreadsheet (required)

The Presentation Package MUST include a commentary spreadsheet which includes headlines and commentary for each of the to be included in the Insights platform.

The catalog spreadsheet is subject to the following requirements:
  - MUST be located in the `./input_data` directory of the Presentation Package
  - MUST be called "commentary.xlsx"
  - MUST be in Microsoft Excel format
  - MUST be described by a valid Frictionless Resource descriptor, included in the "resources" section of the Presentation Package descriptor (described above). The name of the resource MUST be "commentary".
  - MUST comply with the schema for the MORPC Insights Tileset Commentary (see "Related Resources" section)
  - MUST include a record for each tile to be displayed in the Insights platform. Each record corresponds to a geography.
  - All records MUST have values for the following fields: GeographyType, GeographyName, Headline, Commentary, DataProductURL
  - The ThumbnailURL field MUST be populated if the `_visualizationSpec` property in the Presentation Package descriptor is set to "useProvided". In that case, each record MUST contain a **relative path** which points to the visualization for the indicated geography which should be displayed in the Insights platform. The figures MUST be located in a subdirectory named "figures" in the root directory of the Presentation Package (i.e. `./figures`).
    
#### Thumbnail image collection

If the `_visualizationSpec` property in the Presentation Package descriptor is set to "useProvided", the Presentation Package MUST include a set of thumbnail data visualizations, as described in the "Visualization Specification" section below. The visualizations MUST be located in a subdirectory named "figures" in the root directory of the Presentation Package.

## Visualization Specification
### Visualization requirements

Thumbnail visualizations used on MORPC Insights tiles are subject to the following requirements:
  - MUST be renderable by all common web browsers
  - MUST be static content (i.e. must be an image file format)
  - MUST be stored in such a way that they can be displayed via a single HTTP request (i.e. it must be possible to link directly to the image, not via some page with the image embedded)
  - SHOULD be stored in Scalable Vector Graphics (SVG) format.  MAY be stored in well-supported raster formats instead (e.g. PNG, GIF, JPG), however in this case the images SHOULD be stored with sufficiently high resolution that they will not suffer any noticable degradation when viewed on different display sizes. Lossless encodings SHOULD be used whenever practical. Specifically JPEG SHOULD be avoided.
  - MUST have an aspect ratio of approximately 16:9 (as of September 2026, the need for this requirement is being reconsidered.
  - SHOULD comply with digital accessibility standard WCAG version 2.1 level AA or better in accordance with [U.S. Dept of Justice 2024 Rule on the Accessibility of Web Content and Mobile Apps](https://www.ada.gov/resources/2024-03-08-web-rule/).

### Visualization specification language

A visualization may be specified as a YAML object that contains the details needed to automatically construct a set of MORPC Insights thumbnail visualizations from the provided data.

**As of September 2026, the visualization specification language has not yet been implemented.** At this time it is necessary to produce the visualizations by some other means.

## Revision history

### 2026-09-21 Initial release

This version represents a work-in-progress draft.  The concepts described herein are being co-developed with the documentation.  Changes should be expected.
