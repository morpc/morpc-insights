# Design Specification - MORPC Insights Platform

## Related documents

  - [Frictionless Data Specifications](https://specs.frictionlessdata.io/)

## Glossary
  - Tile – A user interface feature rendered by the Insights platform which provides a view of the content of a data product that is specific to a particular geography.  Each tile includes a thumbnail image, headline, and commentary that has been curated for the geography, as well as a link to the associated data product and a link to a resource containing more information.
  - Data product – A visual representation of some data which is publicly accessible online and has been selected to be featured on the Insights platform by way of a set of tiles.
  - Tileset – The collection of tiles displayed in the platform which are associated with a particular data product, irrespective of geography.
  - Tileset package - A network accessible file in Frictionless Data Package format (see "Related documents") that identifies and links to all of the artifacts required for a tileset.
  - Data Kit
  - Presentation Kit
  - Spotlight
  - Region type
  - GEOID
  - Category

## Components

### Products

#### MORPC Insights platform web application

##### Assets
  - ArcGIS Online item: https://morpc.maps.arcgis.com/home/item.html?id=6386adc86d3b46b380187e49f0a617de
  - Experience builder architecture diagram: https://github.com/morpc/morpc-insights/blob/main/doc/Experience%20Builder%20diagram.drawio
  - Application state diagram: https://github.com/morpc/morpc-insights/blob/main/doc/Frontend%20state%20diagram.drawio

##### Summary
A web application implemented using ArcGIS Experience builder that displays tiles containing data visualizations and insights on various topics for the Central Ohio region and the counties and communities therein.

##### Detailed description
This is the primary product associated with MORPC Insights.  It is a web application implemented using ArcGIS Experience builder that displays tiles containing data visualizations and insights on various topics for the Central Ohio region and the counties and communities therein.  Users select their geography of interest from a selector menu and the web app populates a set of tiles associated with the geography.  Each tile includes a data visualization, a headline that captures the main insight to be taken from the visualization, and a few sentences of additional content elaborating on insight(s).  Each tile also includes links to a high-resolution version of the visualization, a target data product (often interactive) that allows the user to explore the data in more detail, and technical documentation and raw data.

#### Parent data products

##### Assets

Varies by data product.

##### Summary
Each tile shown in the web app is derived from a parent data product (e.g. spreadsheet, ArcGIS Dashboard, etc) that is maintained by MORPC or a partner organization. Each tile provides a link to its parent data product.


##### Detailed description

At its heart, the MORPC Insights is a tool for curating a collection of data products and highlighting actionable insights found in those data products. The curation is effected by the display of tiles in the web app. "Parent data product" refers to the data product from which each tileset is derived.  Each tile includes a link back to its parent data product.  Often the parent data product is an interactive visualization such as an ArcGIS Dashboard, but it could take nearly any form including but not limited to spreadsheets, static images, Jupyter notebooks, or documents. Parent data products may be owned/maintained by MORPC or by a partner organization.

### Data

#### Insights tilesets (various)

### Metadata

#### Insights catalog

### Configuration files

#### Tileset configuration

##### Assets
  - Config file: https://github.com/morpc/morpc-insights/blob/main/config/tileset_config.xlsx
  - Schema files
    - Default table: https://github.com/morpc/morpc-insights/blob/main/config/tileset_config-Default.schema.yaml
    - Override table: https://github.com/morpc/morpc-insights/blob/main/config/tileset_config-Override.schema.yaml
    - Tile lookup table: https://github.com/morpc/morpc-insights/blob/main/config/tileset_config-TileLookup.schema.yaml
  - Resource file: https://github.com/morpc/morpc-insights/blob/main/config/tileset_config.resource.yaml

##### Summary
Master inventory of all available tilesets and tiles. Controls what tiles appear in the catalog and in what order.

##### Detailed description
This workbook is the master inventory of all available tilesets and tiles. Because tileset data and metadata may be stored in arbitrary (network accessible) locations, the workbook includes links to tileset metadata, which in turn provides pointers to associated assets.  Because it may be desirable from time to time to exclude certain tilesets or tiles from display in the web app, this workbook also allows the web app maintainer to control which tilesets are published and which are not.  It also allows the web app maintainer to specify the priority (display order) of the published tilesets. Finally, it allows the web app maintainer to assign a category to each tileset.  The tileset-level settings can be overridden on a tile-by-tile basis.


#### Insights geography list

##### Assets
  - Config file: https://github.com/morpc/morpc-insights/blob/main/config/morpc_insights_geolist_001.csv
  - Schema file: TBD
  - Resource file: TBD

##### Summary
Controls which geographies are selectable in the web app

##### Detailed description
Controls which geographies are listed in the geography selectors in the web app.  Geographies which are included in this list will be selectable via the app, and the tiles defined for that geography in the catalog will be made accessible via the app.

#### Insights category list

##### Assets
  - Config file: https://github.com/morpc/morpc-insights/blob/main/config/morpc_insights_categorylist.csv
  - Schema file: TBD
  - Resource file: TBD
##### Summary
Controls which categories are selectable in web app

##### Detailed description
As of this February 2026, this file is not used.  When implemented, this file will control what categories are listed in the category selector in the web app.  Selecting a category will allow the user to filter the tiles for the currently-selected geography to the subset assigned to a specific category.

### Manual workflows

#### Update web app configuration

##### Assets
  - Workflow description: TBD

##### Summary
Push updates for critical config files and metadata to ArcGIS online, effectively changing what geographies and categories and tiles are made available via the web app.

##### Detailed description
In this workflow, a technician manually publishes a set of files to ArcGIS Online, overwriting the existing versions.  The new versions of the files are automatically used by the web app to populate the geography and category selectors, and to populate the tiles for the selected geography/category. It is expected that the manual process will eventually be automated and incorporated into the Insights update script (see below)

### Scripts

#### Insights update script

##### Assets
  - Script file: TBD

##### Summary
Assemble metadata for all desired tilesets into a single catalog.

##### Detailed description
This script produces a complete catalog of tilesets to be displayed in the web app from distributed metadata included in the various tileset packages.  The web app maintainer controls where the tileset metadata is found, and which of the available tilesets are included in the catalog, as well as their category and priority.  The configuration is specified in the tileset configuration file (see above).

#### Insights tileset staging script

## Interfaces

## Product inventory

### Web application

### Metadata spreadsheet

### Data products

### Deep dive reports

