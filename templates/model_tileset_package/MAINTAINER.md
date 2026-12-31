# MORPC Insights Tileset Package Maintainer's Guide - Model Tileset Package

## Introduction

Every Tileset Package is required to include a Maintainer's Guide.  The Maintainer's Guide is a text file in GitHub Markdown format that is intended to capture the processes necessary to maintain and update the tileset.  The guide is intended primarily the benefit of future tileset maintainers, however it may be useful to tileset users who wish to understand how the tileset was constructed in more detail. The format and contents are not strictly controlled by the Tileset Package Specification, however it should include at least the following content:

    - Tileset name
    - Introduction (brief description of the tileset and an explanation that the document is intended to capture the maintenance activities required for the tileset)
    - Timing and/or triggers for updates
    - Detailed procedures for how to update all required elements of the Tileset Package and any associated artifacts.
      - This typically includes the dashboard or other data product that the user sees when they click the "Explore the featured data product" link on the tile.
      - Ideally the procedures would be detailed enough that someone with no prior experience with the Tileset Package could update it using only the information found in the document and any referenced documents.

 This document describes how to update the example intercensal population data and associated example visualizations which are included in the Model Tileset Package. This document and the content it references is intended for demonstration purposes only and should not be used for other purposes. 

## Expected update cycles

Within the first few years following a decennial census, the U.S. Census Bureau releases a new set of intercensal population estimates which reflect their best estimates of the population in the years between the latest census and the preceeding census.  Thus, the data contained in the Model Tileset Package could be updated approximately every 10 years.  This is atypical for a tileset.  Most tilesets are updated annually.  Sometimes a tileset (such as [insights-pop](https://github.com/morpc-insights/insights-pop) is derived from data from multiple sources which are updated with different frequencies.  In such cases it useful to list those sources and their update frequencies.

## Update procedure

### Pre-requisites

  - Wait for the Census Bureau to release a new set of intercensal estimates. The next set is expected to be released in the early 2030s (perhaps 2032).
  - Execute the upstream workflow [morpc-censuspep-standardize/morpc-censuspep-standardize-county-intercensal](https://github.com/morpc/morpc-censuspep-standardize/blob/main/morpc-censuspep-standardize-county-intercensal.ipynb) to capture the latest intercensal estimates in standardized form. Some updates to the workflow may be required.
  - Execute the upstream workflow [morpc-pop-collect](https://github.com/morpc/morpc-pop-collect) to integrate the new intercensal estimates with MORPC's other standardized population data.
  - Verify that the outputs for the upstream workflow [morpc-geos-collect](https://github.com/morpc/morpc-geos-collect) are available on your system. These outputs are used to assign names to the geographies included in the population data.

### Step 1: Update tileset package output data

  - Modify the `pop-intercensal.ipynb` notebook as needed to account for the new vintage of intercensal estimates.
  - Run all cells in the notebook from start to finish
  - Inspect the output data table to make sure the new intercensal estimates were incorporated correctly.

### Step 2: Update the figures

  - Modify the `misc/generate_figures.ipynb` notebook as needed to account for the new vintage of intercensal estimates.
  - Run all cells in the notebook from start to finish
  - Inspect the figures to make sure the new intercensal estimates were incorporated correctly.

### Step 4: Update the featured data product

Each Insight tile includes a link to a featured data product.  Usually this is an interactive dashboard. For an actual tileset, you would need to update the featured data product to include the updated data.  The process for this will depend on how the featured data product is implemented.  For example, if the data product is an ArcGIS Dashboard the process usually involves overwriting the existing data in ArcGIS Online with the updated data (produced above) then making any required tweaks to the dashboard to accommodate the new data.  There is no tileset associated with the Model Tileset Package, therefore there is no featured data product to update.

### Step 3: Update the catalog

Note: These instructions assume that you are the subject matter expert for this data and that you are prepared to produce insightful headlines and commentary based on the data. If there is another person who would be more appropriate for the task, ask them to complete these steps instead.

  - Open the catalog spreadsheet, `catalog.xlsx`, in your spreadsheet software.
  - For each geography (record) in the table, study the corresponding chart that was produced by the notebook in the previous step and note any interesting patterns, trends, etc. Add a succint headline for the record in the "Headline" column that expresses the key takeaway for that geography. Then write some brief commentary in the "Commentary" column that elaborates on the takeaway.
  - If any of the changes to the featured data product resulted in changes to the values in the "DataProductURL" column, update those values.
  - Save your changes and close your spreadsheet software.

### Step 4: Update the tileset package descriptor

The tileset package descriptor (`tileset.package.yaml`) includes a machine-readable inventory of all artifacts associated with the Tileset Package. Typically the entries for some artifacts (especially data files) include file hashes and file sizes to allow the user to verify the integrity of those files.  Review the tileset package descriptor and update any file hashes and file sizes that may have changed due to the updated data (especially the output data and the catalog).  As you review the content make any other incidental updates that may be warranted given the new data (perhaps including the title and description).

### Step 4: Push changes to github

Commit your changes in Git and push the branch to GitHub.  Initiate a pull request to merge the branch into main.
