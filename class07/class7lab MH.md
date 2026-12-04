# class7-machine learning
Maryam Howayer

- [Background](#background)
- [K-means Clustering](#k-means-clustering)
- [Hierarchical Clustering](#hierarchical-clustering)
- [Principal component Analysis
  (PCA)](#principal-component-analysis-pca)
- [Data Import](#data-import)
- [PCA to the rescue](#pca-to-the-rescue)

## Background

today we will explore some unsupervised machine learning methods that
are very popular in bioinfomratics, includings clustering and
deminsonality reduction methids

## K-means Clustering

The main function is “base R” for the K is called `kmeans()`.

Before going too deep lets make up some data tool cluster where we know
what the answer should be. For this we can use the `rnorm()` function

``` r
rnorm(10)
```

     [1] -0.3932833 -1.0396675  1.3199506  1.3711054  0.1302281  0.2725546
     [7] -0.6824324 -1.3180352  0.2219183  0.4555156

``` r
hist(rnorm(1000))
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3:

``` r
x <- c( rnorm(30, mean=3), 
     rnorm(30, mean=-3))

x
```

     [1]  3.068051  2.404139  2.565925  2.392670  3.485714  2.846196  2.344290
     [8]  1.395840  3.934839  1.811897  2.694099  5.503820  3.249549  3.217189
    [15]  2.551388  2.450638  1.720478  4.265840  4.193570  1.562905  3.432910
    [22]  2.341649  4.528778  2.537205  2.980598  3.021645  3.542299  3.926857
    [29]  1.360605  4.177195 -3.331718 -3.066646 -2.372187 -2.991609 -2.548510
    [36] -1.592476 -2.032028 -3.689133 -3.823330 -4.311265 -3.299324 -1.818496
    [43] -4.488901 -3.461746 -3.047707 -4.403039 -3.000783 -1.603295 -1.602541
    [50] -2.802631 -4.011483 -2.857469 -2.418791 -2.969459 -3.269072 -1.894590
    [57] -2.298414 -1.897462 -3.117472 -3.916521

``` r
z <- cbind(x=x, y=rev(x))
z
```

                  x         y
     [1,]  3.068051 -3.916521
     [2,]  2.404139 -3.117472
     [3,]  2.565925 -1.897462
     [4,]  2.392670 -2.298414
     [5,]  3.485714 -1.894590
     [6,]  2.846196 -3.269072
     [7,]  2.344290 -2.969459
     [8,]  1.395840 -2.418791
     [9,]  3.934839 -2.857469
    [10,]  1.811897 -4.011483
    [11,]  2.694099 -2.802631
    [12,]  5.503820 -1.602541
    [13,]  3.249549 -1.603295
    [14,]  3.217189 -3.000783
    [15,]  2.551388 -4.403039
    [16,]  2.450638 -3.047707
    [17,]  1.720478 -3.461746
    [18,]  4.265840 -4.488901
    [19,]  4.193570 -1.818496
    [20,]  1.562905 -3.299324
    [21,]  3.432910 -4.311265
    [22,]  2.341649 -3.823330
    [23,]  4.528778 -3.689133
    [24,]  2.537205 -2.032028
    [25,]  2.980598 -1.592476
    [26,]  3.021645 -2.548510
    [27,]  3.542299 -2.991609
    [28,]  3.926857 -2.372187
    [29,]  1.360605 -3.066646
    [30,]  4.177195 -3.331718
    [31,] -3.331718  4.177195
    [32,] -3.066646  1.360605
    [33,] -2.372187  3.926857
    [34,] -2.991609  3.542299
    [35,] -2.548510  3.021645
    [36,] -1.592476  2.980598
    [37,] -2.032028  2.537205
    [38,] -3.689133  4.528778
    [39,] -3.823330  2.341649
    [40,] -4.311265  3.432910
    [41,] -3.299324  1.562905
    [42,] -1.818496  4.193570
    [43,] -4.488901  4.265840
    [44,] -3.461746  1.720478
    [45,] -3.047707  2.450638
    [46,] -4.403039  2.551388
    [47,] -3.000783  3.217189
    [48,] -1.603295  3.249549
    [49,] -1.602541  5.503820
    [50,] -2.802631  2.694099
    [51,] -4.011483  1.811897
    [52,] -2.857469  3.934839
    [53,] -2.418791  1.395840
    [54,] -2.969459  2.344290
    [55,] -3.269072  2.846196
    [56,] -1.894590  3.485714
    [57,] -2.298414  2.392670
    [58,] -1.897462  2.565925
    [59,] -3.117472  2.404139
    [60,] -3.916521  3.068051

``` r
x <- c( rnorm(30, mean=3), 
     rnorm(30, mean=-3))
z<-cbind(x=x, y=rev(x))
z
```

                   x          y
     [1,]  2.5093092 -2.7863123
     [2,]  3.4955876 -2.1786841
     [3,]  4.5816231 -3.0721871
     [4,]  1.6379408 -2.2320863
     [5,]  2.0110173 -3.0256804
     [6,]  3.4887188 -2.3921924
     [7,]  3.0790467 -3.8244341
     [8,]  2.6245563 -2.2594620
     [9,]  2.8118925 -2.9648277
    [10,]  3.6322191 -2.8735591
    [11,]  1.8948241 -1.3737143
    [12,]  3.2781152 -3.1748983
    [13,]  3.5998145 -2.2824033
    [14,]  2.9216229 -2.2552069
    [15,]  3.1802942 -2.9113051
    [16,]  2.2507440 -3.4243629
    [17,]  3.0107825 -2.5186658
    [18,]  3.2236016 -2.1965622
    [19,]  3.3576730 -4.3706787
    [20,]  2.6270083 -3.2940266
    [21,]  3.8094809 -3.3880278
    [22,]  2.2591409 -2.2733845
    [23,]  1.7916445 -2.2617485
    [24,]  2.6736708 -1.6544628
    [25,] -0.1866602 -1.9706977
    [26,]  2.7628814 -2.6313695
    [27,]  3.1722419 -2.6520977
    [28,]  2.7924061 -1.9876433
    [29,]  1.6487765 -4.0663861
    [30,]  4.0810392 -2.6859303
    [31,] -2.6859303  4.0810392
    [32,] -4.0663861  1.6487765
    [33,] -1.9876433  2.7924061
    [34,] -2.6520977  3.1722419
    [35,] -2.6313695  2.7628814
    [36,] -1.9706977 -0.1866602
    [37,] -1.6544628  2.6736708
    [38,] -2.2617485  1.7916445
    [39,] -2.2733845  2.2591409
    [40,] -3.3880278  3.8094809
    [41,] -3.2940266  2.6270083
    [42,] -4.3706787  3.3576730
    [43,] -2.1965622  3.2236016
    [44,] -2.5186658  3.0107825
    [45,] -3.4243629  2.2507440
    [46,] -2.9113051  3.1802942
    [47,] -2.2552069  2.9216229
    [48,] -2.2824033  3.5998145
    [49,] -3.1748983  3.2781152
    [50,] -1.3737143  1.8948241
    [51,] -2.8735591  3.6322191
    [52,] -2.9648277  2.8118925
    [53,] -2.2594620  2.6245563
    [54,] -3.8244341  3.0790467
    [55,] -2.3921924  3.4887188
    [56,] -3.0256804  2.0110173
    [57,] -2.2320863  1.6379408
    [58,] -3.0721871  4.5816231
    [59,] -2.1786841  3.4955876
    [60,] -2.7863123  2.5093092

``` r
plot(z)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
k <- kmeans(z, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.699433  2.800700
    2  2.800700 -2.699433

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 37.68229 37.68229
     (between_SS / total_SS =  92.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e the clustering
> vector a.k.a memebership vector or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. make a results figure showing our data colored by cluster
> memebership and for bonus points add the cluster centers in a
> different color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="magenta", pch=15, cex=2)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run K-means again and cluster into 4 grps and show the results
> figure as above.

``` r
k2 <- kmeans(z, center=4)
plot(z, col=k2$cluster)
points(k$centers, col="magenta", pch=15, cex=2)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans with different values of `centers` begtween 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
 #cat(i, "\n")
 k <- kmeans(z, centers = i)
 ans <- c(ans, k$tot.withinss)
}
```

``` r
ans
```

     [1] 982.90870  75.36457  60.97852  54.10543  39.84911  35.89875  37.64723
     [8]  27.67245  22.14550  19.53641

``` r
plot(ans, typ="o")
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function for the hierarchical clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z) 
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

There is a specific plot for Hclust and that’s a tree/dendogram

``` r
plot(hc)
abline(h=8, col="magenta")
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-15-1.png)

We can “cut” the tree at a given height to yield groupings (i,e
clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 1 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of the `h=` height value

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 1 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a result figure of our data `z` colored by our hierachial
> clustering results:

``` r
plot(z, col=grps)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-18-1.png)

## Principal component Analysis (PCA)

Here we paly with some silly data oon the unhealhty eating habits of
floks from the UK

## Data Import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
x
```

                         X England Wales Scotland N.Ireland
    1               Cheese     105   103      103        66
    2        Carcass_meat      245   227      242       267
    3          Other_meat      685   803      750       586
    4                 Fish     147   160      122        93
    5       Fats_and_oils      193   235      184       209
    6               Sugars     156   175      147       139
    7      Fresh_potatoes      720   874      566      1033
    8           Fresh_Veg      253   265      171       143
    9           Other_Veg      488   570      418       355
    10 Processed_potatoes      198   203      220       187
    11      Processed_Veg      360   365      337       334
    12        Fresh_fruit     1102  1137      957       674
    13            Cereals     1472  1582     1462      1494
    14           Beverages      57    73       53        47
    15        Soft_drinks     1374  1256     1572      1506
    16   Alcoholic_drinks      375   475      458       135
    17      Confectionery       54    64       62        41

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
```

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-21-1.png)

a Plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-22-1.png)

for a heat map we can use the **pheatmap** and install it with
“install.packages()”

``` r
library(pheatmap)

pheatmap(x)
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-23-1.png)

## PCA to the rescue

The main function in “base R” for the PCA is called `prcomp()`

for this function we will want to take the tranpose `t()` of our data so
we analyze the foods.

``` r
pca <- prcomp( t(x) )
```

We can see how well our Pcs are doing: `summary(pca)`

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Lets make our main PC plot results figure

``` r
ggplot(pca$x) + 
  aes(PC1,PC2) +
  geom_point(col=c("orange","red", "blue", "darkgreen"))
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-27-1.png)

Finally, Lets plot the variable “loadings i.e how the original variables
contributes to the PC1

``` r
ggplot(pca$rotation) + 
  aes(PC1,rownames(pca$rotation)) + 
  geom_col()
```

![](class7lab-MH_files/figure-commonmark/unnamed-chunk-28-1.png)

Conclusion: Ireland consumes alot of potatoes and soft drinks
