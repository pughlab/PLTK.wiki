# Preprocessing Tools

## R: utils.R
**Purpose**: A set of small R functions that extends the functionality of existing R functions, or creates helper/wrapper scripts for standardizing data formats

* **getRleIdx()** = Similar to the rle() function, but gives start, end and NA indices on top of the existing "length" and "values".  Easily viewed using str() on the return object().

* **dataframeToGranges()** = Uses a set of complex regex expression to automatically parse the chromosome, start_idx, and end_idx from a dataframe of segments to create a GRanges object.  Also accepts standard GRanges arguments that you would normally pass in to define extra information.