# Visualization

## R: sigClusterBreakpoints()
**Purpose**: Takes a list of copy-number segments and tries to identify regions where there are consecutive segments less than a pre-designed segment size.  Within these regions, it finds the longest string of consecutive segments that are less than the pre-designed segment size, annotates it, and reports them back in a list for downstream analysis.

**Usage**: demo.sigClusterBreakpoints()
* gr = a granges object; useful to convert it using utils.R::dataframeToGranges() function
* binsize = Maximum length of segments you are interested in

**Output**: A list containing of all regions containing consecutive segments.  The regions are labelled under elementMetadata as Bins (i.e. bin2), while the longest string of consecutive segments are labelled as subs (i.e. sub1).
```
$bin2
GRanges object with 3 ranges and 2 metadata columns:
    seqnames     ranges strand |      Bin      sub
       <Rle>  <IRanges>  <Rle> | <factor> <factor>
  3     chr1 [ 71,  95]      + |     bin2     sub1
  4     chr1 [ 96, 106]      + |     bin2     sub1
  5     chr1 [107, 143]      + |     bin2     sub2
  -------
  seqinfo: 1 sequence from an unspecified genome; no seqlengths

$bin4
GRanges object with 1 range and 2 metadata columns:
     seqnames     ranges strand |      Bin      sub
        <Rle>  <IRanges>  <Rle> | <factor> <factor>
  10     chr1 [521, 533]      + |     bin4     sub1
  -------
  seqinfo: 1 sequence from an unspecified genome; no seqlengths
...
```