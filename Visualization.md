# Visualization

## R: plotScatterLine()
**Purpose**: Creates a stripchart, boxplot, or violin plot for each group and then offers the option to link changes between individual elements between groups. If rownames or a labelled vector in a list is provided, it will annotate the top X differences between groups based on taking the max difference for a given element across all groups.

**Usage**: demo.plotScatterLine()
* groups = a labeled matrix, dataframe or list containing multiple groups (cols)
* targ.pnt = Individual targets based on rownames or labelled vectors in list
* top.anno = Annotate the top X differences between groups [default=10]
* y.lim = provide only if specific min/max required c(min,max)
* withVioin = boolean if violin contour to be drawn
* withBox = boolean if box contour to be drawn
* vio.col = vector containing custom colors for violin fill
* connect = boolean if dots should be connected

**Inputs**: Labelled dataframe, matrix, or list for 2 or more groups (NAs handled) 
```
       A     B     C
d5 0.168 0.939 0.615
e3 0.681 0.772 0.086
q4 0.813 0.001 0.189
m1 0.661 0.155 0.757
q3 0.472 0.027    NA
u1 0.241 0.351 0.465
```
or
```
List of 3
 $ A: num [1:100] 0.168 0.681 0.813 0.661 0.472 0.241 0.259 0.031 0.721 0.719 ...
 $ B: num [1:100] 0.939 0.772 0.001 0.155 0.027 0.351 0.301 0.478 0.854 0.857 ...
 $ C: num [1:100] 0.615 0.086 0.189 0.757 NA 0.465 0.604 0.762 0.315 0.998 ...
```

**Output**:
![]( https://github.com/quevedor2/PLTK/blob/master/visualization_tools/plotScatterLine/demo-output.png )
