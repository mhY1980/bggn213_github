# class 10 candy minni project
Maryam Howayer

- [Background](#background)
- [Data import](#data-import)
- [Exploratory Analysis](#exploratory-analysis)
- [some Interesting Plots and Overall Candy
  Rankings](#some-interesting-plots-and-overall-candy-rankings)
- [Taking a Look at Pricepercent](#taking-a-look-at-pricepercent)
- [Correlation Analysis](#correlation-analysis)
- [Principal Component Analysis](#principal-component-analysis)
- [Mystery Data Set Analysis](#mystery-data-set-analysis)

## Background

Today is nearly Halloween so lets get int he mood and analyze some
halloween candy data from te website 538.

## Data import

538 make their “match-up” data avaliable as a CSV file that can read
into R:

``` r
candy <- read.csv("candy-data.csv", row.names = 1 ) 
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

> Q1. How many different candy types are in this dataset?

``` r
dim(candy)
```

    [1] 85 12

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity == 1)
```

    [1] 38

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
candy["Sour Patch Kids", ]$winpercent
```

    [1] 59.864

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

A: The winpercent is different

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

A: I think it represents T for 1 meaning its assocaited to a chocolate
candy; and F for zero its not a choclate type of candy

## Exploratory Analysis

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
library(ggplot2)
hist(candy$winpercent)
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
library(ggplot2)

ggplot(candy) +
  aes(winpercent) +
  geom_histogram(binwidth= 10, fill= "pink")
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

A: No the values are not symmetrical. The histogram peaks early around
40 and has a much longer, flatter tail stretching out to the right (up
to 85) than it does to the left.

> Q10. Is the center of the distribution above or below 50%?

From the skim candy data the mean windpercent is 50.32 and the median
winpercent is 47.83. So on a median basis the distribution is centered
just below 50%, with the mean only slightly above 50%.

``` r
mean(candy$winpercent)
```

    [1] 50.31676

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

A: choclate is higher ranked than fruit candy

``` r
choc.inds <- as.logical(candy$chocolate)
choc.win <- candy[choc.inds, ]$winpercent

summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
fruit.inds <- as.logical(candy$fruity)
fruit.win <- candy[fruit.inds, ]$winpercent
summary(fruit.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

> Q12. Is this difference statistically significant?

A: yes this is statiscally different the test results were p value of
2.871e-08

``` r
ans <- t.test(choc.win, fruit.win)
round(ans$p.value, 10)
```

    [1] 2.87e-08

## some Interesting Plots and Overall Candy Rankings

> Q13. What are the five least liked candy types in this set?

it would be Nik L nip, boston baked beans, chiclets, and super bubble
and jawbusters

``` r
candy[order(candy$winpercent, decreasing = FALSE), ][1:5, ]
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

> Q14. What are the top 5 all time favorite candy types out of this set?

The top 5 all time candies out of this set is Reeses peanut butter cups,
reeses miniatures, twix, kit-kat, snickers wich appear to be the
choclate, caramal and almondy candies.

``` r
candy[order(candy$winpercent, decreasing = TRUE),][1:5, ]
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> Q15. Make a first barplot of candy ranking based on winpercent values.

see below \> Q16. This is quite ugly, use the reorder() function to get
the bars sorted by winpercent?

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy), winpercent)) +
  geom_col()
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-17-1.png)

Design my own color vector

``` r
my_cols <- rep("pink", nrow(candy))
my_cols[as.logical(candy$chocolate) ] <- "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "red"
```

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, 
      reorder(rownames(candy), winpercent)) +
  geom_col(fill=my_cols) + 
  ylab("")
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
ggsave(filename="barplot.png", 
       height = 30, width = 15, units="cm")
```

![](barplot.png)

> Q17. What is the worst ranked chocolate candy?

A: charelston Chew is the worst

> Q18. What is the best ranked fruity candy?

A: The fruity one thats ranked best is starburst

## Taking a Look at Pricepercent

``` r
library(ggrepel)

ggplot(candy) +
  aes(winpercent, pricepercent,
      labels=row.names(candy)) +
  geom_point (col=my_cols) +
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

A: Reeses’s minature is the best ranked for the least amount of money

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

A:The least popular is Nik L Nip , Nestle smarties, Ring pop, Hershey
Krackel, and hersheys milk chocolates

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

## Correlation Analysis

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

A: The 2 variables that are anti correlated is the the fruity and
Pluribus

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
cij
```

                      chocolate      fruity     caramel peanutyalmondy      nougat
    chocolate         1.0000000 -0.74172106  0.24987535     0.37782357  0.25489183
    fruity           -0.7417211  1.00000000 -0.33548538    -0.39928014 -0.26936712
    caramel           0.2498753 -0.33548538  1.00000000     0.05935614  0.32849280
    peanutyalmondy    0.3778236 -0.39928014  0.05935614     1.00000000  0.21311310
    nougat            0.2548918 -0.26936712  0.32849280     0.21311310  1.00000000
    crispedricewafer  0.3412098 -0.26936712  0.21311310    -0.01764631 -0.08974359
    hard             -0.3441769  0.39067750 -0.12235513    -0.20555661 -0.13867505
    bar               0.5974211 -0.51506558  0.33396002     0.26041960  0.52297636
    pluribus         -0.3396752  0.29972522 -0.26958501    -0.20610932 -0.31033884
    sugarpercent      0.1041691 -0.03439296  0.22193335     0.08788927  0.12308135
    pricepercent      0.5046754 -0.43096853  0.25432709     0.30915323  0.15319643
    winpercent        0.6365167 -0.38093814  0.21341630     0.40619220  0.19937530
                     crispedricewafer        hard         bar    pluribus
    chocolate              0.34120978 -0.34417691  0.59742114 -0.33967519
    fruity                -0.26936712  0.39067750 -0.51506558  0.29972522
    caramel                0.21311310 -0.12235513  0.33396002 -0.26958501
    peanutyalmondy        -0.01764631 -0.20555661  0.26041960 -0.20610932
    nougat                -0.08974359 -0.13867505  0.52297636 -0.31033884
    crispedricewafer       1.00000000 -0.13867505  0.42375093 -0.22469338
    hard                  -0.13867505  1.00000000 -0.26516504  0.01453172
    bar                    0.42375093 -0.26516504  1.00000000 -0.59340892
    pluribus              -0.22469338  0.01453172 -0.59340892  1.00000000
    sugarpercent           0.06994969  0.09180975  0.09998516  0.04552282
    pricepercent           0.32826539 -0.24436534  0.51840654 -0.22079363
    winpercent             0.32467965 -0.31038158  0.42992933 -0.24744787
                     sugarpercent pricepercent winpercent
    chocolate          0.10416906    0.5046754  0.6365167
    fruity            -0.03439296   -0.4309685 -0.3809381
    caramel            0.22193335    0.2543271  0.2134163
    peanutyalmondy     0.08788927    0.3091532  0.4061922
    nougat             0.12308135    0.1531964  0.1993753
    crispedricewafer   0.06994969    0.3282654  0.3246797
    hard               0.09180975   -0.2443653 -0.3103816
    bar                0.09998516    0.5184065  0.4299293
    pluribus           0.04552282   -0.2207936 -0.2474479
    sugarpercent       1.00000000    0.3297064  0.2291507
    pricepercent       0.32970639    1.0000000  0.3453254
    winpercent         0.22915066    0.3453254  1.0000000

``` r
corrplot(cij)
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

A: My prediction is that chocolate and fruity will have the largest
contributions (loadings) to PC1. This is because the corrplot highlights
a very strong negative correlation between them, showing they are
essentially mutual exclusives in the candy market. Because they
represent the two opposing extremes in the dataset, they will drive the
most variance and separation between candies along the first principal
component..

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=TRUE)
       summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

A score plot of My PCA results

``` r
ggplot(pca$x) +
  aes (PC1,PC2, labels= row.names(pca$x)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols)
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x)
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols, size= 2) +
        geom_text_repel(col=my_cols, size=2, max.overlaps = 3)
p
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title=" Halloween Candy PCA Space Map",
       subtitle= "Colored by type: choclate bar(darkbrown), choclate(chocolate) other(pink), fruirty(red)",  
       caption= "Data from 538")
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-28-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

A: The original variables picked up strongly by PC1 in the positive
direction are fruity, pluribus, and hard. Yes, this makes sense because
these variables are highly associated with one another in the dataset.
We saw this relationship highlighted previously in the Correlation Plot,
which showed these features are positively correlated with each other,
and we see them physically grouped together on the right side of the
Halloween Candy PCA Space Map.

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(colnames(candy),PC1)) + 
  geom_col() + 
  ylab("")
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A: Based on the data, the profile of a “winning” candy is a
chocolate-based candy bar containing elements like caramel or nougat,
which carries a higher relative price point (pricepercent) and results
in a high win percentage (winpercent).

## Mystery Data Set Analysis

``` r
# Read a mystery 3D dataset - what could it be?
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

A: Tea and Caramel

``` r
# Step 1: Compute the covariance matrix
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

Answer: the total variance captures bt the first teo principal
components is 61.18% and 83.49% , no it doesnt make sense to represent a
3D pbject because we cant tell what it is based on that plot

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

A: The mystery data set is a tea pot, yes this makes sense because it
was rotated in the data and now it looks more 2-D instead of 3D. the
aspect of the 3d rotation was lost in this case

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](class10minnicandy_files/figure-commonmark/unnamed-chunk-35-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

A: Yes, it makes sense the values are not not changing the orientation
can change tho because of the axis and how we can rotate. and sign flips
are normal in PCA plots. I think this occurs because of the eigenvectors
are not unique with respect to direction
