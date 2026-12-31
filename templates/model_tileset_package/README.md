# Model Tileset Package

## Version

Current version: 2026.12.31

## Contributors

MORPC Data Team, Mid-Ohio Regional Planning Commission, dataandmaps@morpc.org

## Introduction

The content contained in this repository represents a model MORPC Insights Tileset Package as defined in the [MORPC Insights Tileset Package Specification](https://github.com/morpc/morpc-insights/blob/main/doc/Design%20Specification%20-%20Insights%20Tileset%20Package.md). It is meant to give the reader an intuitive understanding of the Tileset Package concept and may be useful as a template for creating new Tileset Packages.  The model Tileset Package incorporates content from the Model Data Package and Model Presentation package.  Although it is possible to create a Tileset Package from scratch, this model also serves as an example of how a Tileset Package may be assembled from an existing Data Package and Presentation Package, each of which could be provided by a different contributor.  A Tileset Package may be assembled manually, however MORPC has created some tools to assist with the creation, manipulation, and validation of Data Packages, Presentation Packages, and Tileset Packages.  Those tools are described in detail in the [MORPC Insights Tileset Owner's Manual](https://github.com/morpc/morpc-insights/blob/main/doc/MORPC%20Insights%20Tileset%20Owners%20Manual.md).  Any artifacts contained herein are intended for demonstration purposes and should not be used for other purposes.  In the event that this model Tileset Package deviates from the Tileset Package Specification, the requirements in the specification will supersede the contents of the model Tileset Package.

## Data

This Tileset Package features intercensal population estimates for the MORPC 15-county region and its constituent counties, as provided by the U.S. Census Bureau.

Data file: `output_data/pop-intercensal.csv`

Schema: `output_data/pop-intercensal.schema.yaml`

## Processes

The output data is assembled automatically using a Python script implemented as a Jupyter notebook.  The script extracts the intercensal estimates from a standardized collection of population data from various sources maintained by MORPC and performs some light transformations.

Process documentation: `pop-intercensal.ipynb`

A set of simple charts depicting the population time series for each geography are created by an auxiliary Python script (also implemented as a Jupyter notebook).  This script is not a required component of a Tileset Package and is included solely for convenience when updates are required to the figures.  It is, however, a good example of how a Tileset Package may include auxiliary process descriptions.

Process documentation: `misc/generate_figures.ipynb`

## Catalog

The catalog spreadsheet includes links to visualizations of the data for each included geography as well as expert commentary for select geographies describing key insights suggested by the data.

Catalog: `catalog.xlsx`

## Other artifacts

For details about other artifacts contained in this repository, see the Tileset Package descriptor.

Tileset Package descriptor: `tileset.package.yaml`
