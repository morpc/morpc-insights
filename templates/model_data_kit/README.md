# Data Kit - County Components of Population Change (demonstration only)

## Version

Current version: 2024-11-07

## Provider

  - Organization: [Mid-Ohio Regional Planning Commission](https://morpc.org)
  - Contact: 
    - Name: Adam Porr
	- E-mail: aporr@morpc.org
	- Phone: 614-233-4216

## Disclaimer

This data kit is known as the MORPC Insights Data Kit model implementation. It is intended to be used for demonstration purposes only.  It may be used as a starting point for production data kits, however the user should be aware that the example contents contained herein are not comprehensive of all possible use cases.  The example processes and data contained herein are for demonstration purposes only and should not be used for production work.

## Introduction

Each year the U.S. Census Bureau Population Estimates Program produces point estimates of county populations as of July 1 and estimates of the factors of change for the prior year. Factors of population change include births, deaths, and net migration. Also included in the data are natural change (i.e. births minus deaths) and estimates of domestic net migration and international net migration. The estimates are produced by using the last decennial census count as a baseline and accounting for estimates of the incremental change. The dataset produced each year is known as a "vintage" and includes updated estimates for all years since the last decennial census. 

## Outputs

This data kit includes two standardized outputs derived from a single vintage of of Census PEP data:

  - A long-form table that could (hypothethically) be used to drive a dashboard on the MORPC Insights platform (`./output_data/censusPEPLong.csv`)
  - A spatial dataset with attributes in wide form that is appropriate for use in GIS software and could (hypothetically) be use to feed an ArcGIS Online web map (`./output_data/censusPEPGeos.gdb.zip`)
  
Each output is accompanied by a [Frictionless Resource file](https://specs.frictionlessdata.io/data-resource/), which provides a high-level description of the data and a link to the associated table schema.  The Resource file also provides the [MD5 checksum](https://en.wikipedia.org/wiki/Md5sum) ("hash") and the file size ("bytes") of the data file to allow for integrity checking.

The table schema is described by a [Frictionless Schema file](https://specs.frictionlessdata.io/table-schema/), which describes each of the fields contained in the table, including its name and type, and sometimes provides additional metadata about the table.

## Processes

The outputs are produced by a series of two processes which are meant to be executed in sequence:

  1. A fully-automated process implemented as a Jupyter notebook (`./01-standardize_censuspep_data.ipynb`) retrieves the raw data from the Census PEP website and produces the standardized long-form table (`./output_data/censusPEPLong.csv`) described above, plus a standardized wide-form table (`./output_data/censusPEPWide.csv`), which serves as an input to the next process.
  2. A manual ArcGIS-based process described by a Word document (`./02-Prepare spatial dataset for Census PEP County Components of Change.docx`) starts with the wide-form table described above, extracts the statistics for the latest year, and joins the data to the county boundary polygons to produce the spatial dataset described above.
  
It should be noted that the second process is a trivial example intended to demonstrate the possibility of using a combination of automatic and manual processes.  Ideally, for production use the two processes would be integrated into a single fully-automated process.

## Inputs

The processes require two inputs, namely:

  1. Census PEP components of county population change, 2023 vintage (`./input_data/co-est2023-alldata.csv`)
  2. TIGER/Line Shapefile for U.S. Counties, 2022 vintage
  
The Shapefile is not included in the data kit due to its size and the fact that it is easily retrievable.  Additional details about both inputs (and the outputs and processes described above) may be found in the data kit configuration file (`./data_config.yaml`).

## Revision history

Revisions are listed in reverse chronological order.

### 2024-11-07 Adam Porr <aporr@morpc.org>

Eliminate references to "assets" folder, which is no longer required. Minor clarifications and formatting changes.

### 2024-04-30 Adam Porr <aporr@morpc.org>

Initial release. This version of the specification has not been extensively tested in practical use cases and should be considered to be an alpha release.
