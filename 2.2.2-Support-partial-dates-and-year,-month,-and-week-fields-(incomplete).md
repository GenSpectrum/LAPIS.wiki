In this tutorial, we will cover how to use LAPIS software in two specific cases:

1. When you have sequences with a partial date (e.g., only the year or the year and month)
2. When you want to enable your users to filter and group the sequences by year, month, and week

## Steps

### Step 1: Prepare a metadata file with year, month, and week fields

LAPIS's `date` type only supports complete dates in the ISO-8601 format (e.g., `2023-06-15`). Incomplete dates (e.g., only `2023`) are not valid inputs. To work around this, the first step is to prepare a metadata file that includes fields containing the numeric values of the year, month, and week, in addition to the dates field.

### Step 2: Adapt the LAPIS config

Modify the LAPIS configuration file to include the following fields:
* `date`, with the type set to `date`
* `year`, `month`, and `week`, with their types set to `integer`

## Result

* Now, your LAPIS instance has the following **filter** fields
  * `dateFrom`, `dateTo` - They can be used to filter for sequences that have a known, complete date
  * `yearFrom`, `yearTo`
  * ...
