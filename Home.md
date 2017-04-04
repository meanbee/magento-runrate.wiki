# Installation

## Configuration

After installation, go to System > Configuration > Catalog Inventory and there will be a new section labelled "Meanbee: Run Rate Report".

Here you you will be able to set the "Average Run Week Length". 

More importantly is the lead time attribute that should be used.  You should create a new product attribute, e.g. `lead_time_in_days` and assign to all product attribute sets.  The attribute should be of type text.  This lead time attribute should then populated on products with a number referring to the number of days that it takes to order in.

# Usage

## Regenerating Report

The data is generated using Magento's indexing system.  To regenerate the report with the latest information, go to System > Indexer Management. Then choose the Run Rate option and reindex. 

## Viewing Report

The report can be viewed under Reports > Products > Run Rate in admin. 

# Troubleshooting

See [General FAQ](https://meanbee.atlassian.net/wiki/display/EXT/General+FAQ) for common troubleshooting issues.