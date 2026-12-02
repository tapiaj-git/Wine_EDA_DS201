Wine Quality Analysis
================

GROUP: John Tapia James Pfaff Jacob Dudas

Imported libraries

# **1) Business Understanding**

Instead of interpreting the dataset alone, it is important to research
the variables in our dataset that represent good-quality wine and which
variables we should consider most significant. The quality of wine,
according to the Wine and Spirit Education Trust (WSET), depends on
several factors, evaluated based on their balance, flavor intensity,
complexity, and how long their flavors last after tasting. From a data
standpoint, it is important to consider red and white wines’ acidity,
sweetness, alcohol content, aroma, and balance. The highest-rated wines
do not necessarily have the highest or lowest levels of any variable,
rather, they have different characteristics that work well together.

Now, let’s discuss the significant variables in the dataset. To begin,
one important factor when considering the best wines is acidity, which
contributes to the wine’s overall taste and “freshness”; too much can
make wine sour, while too little can make it taste flat. Another factor
is volatile acidity, which measures certain acids that can create an
unpleasant vinegar smell at high levels. Residual sugar and alcohol
content also affect wine taste substantially, as sweetness can balance
acidity while alcohol content can overpower other flavors. Sulphates are
also worth looking at because they are part of the chemical makeup of
wine and may be related to winemaking practices. Our research on balance
suggests that higher concentrations do not necessarily mean higher
quality, so we want to see whether sulphates have a relationship with
quality and whether that relationship differs between red and white
wines.

The characteristics listed in the dataset suggest that the relationship
between a wine’s chemical makeup and its quality is more complicated
than having higher or lower levels of certain ingredients.

Sources: Green, M. (n.d.). Understanding acidity in wine. Wine & Spirit
Education Trust.
<https://www.wsetglobal.com/news-insights/insight-opinion/understanding-acidity-in-wine/>
Australian Wine Research Institute. (n.d.). Wine flavours, faults and
taints.
<https://www.awri.com.au/industry_support/winemaking_resources/sensory_assessment/recognition-of-wine-faults-and-taints/wine_faults/>

# **2) Data Understanding**

This project analyzes the UCI Wine Quality Dataset, which contains 1,599
red wines and 4,898 white wines from Portugal, for a total of 6,497
observations. Each individual wine observation includes 11 chemical
measurements and a quality score determined by sensory evaluations. All
11 variables are quantitative (ratio and interval), while the quality
score is ordinal. The quality score is on a scale of 0 to 10; in the
dataset, the wines range from 3 to 9, with red wines ranging from 3 to 8
and white wines from 3 to 9.

| Feature | Description | Data Type |
|:---|:---|:---|
| Fixed Acidity | Amount of acids naturally present in wine that do not easily evaporate | Ratio |
| Volatile Acidity | Amount of acids that can produce a vinegar-like taste or smell | Ratio |
| Citric Acid | Amount of citric acid present, which contributes to acidity and freshness | Ratio |
| Residual Sugar | Amount of sugar remaining after fermentation | Ratio |
| Chlorides | Amount of salt present in the wine | Ratio |
| Free Sulfur Dioxide | Amount of sulfur dioxide available to help preserve wine | Ratio |
| Total Sulfur Dioxide | Total amount of sulfur dioxide, including free and bound forms | Ratio |
| Density | Mass per unit volume of wine | Ratio |
| pH | Measurement of how acidic or basic the wine is | Interval |
| Sulphates | Amount of sulphates present in the wine (distinct from sulfur dioxide) | Ratio |
| Alcohol | Percentage of alcohol in the wine | Ratio |
| Quality | Wine quality rating based on sensory evaluations | Ordinal |
| Color | Wine color (red or white) | Nominal |

Wine Quality Dataset: Feature Descriptions

Based on additional research and discussions with generative AI, pH is
logarithmic rather than a conventional linear scale. It is classified
here as interval because differences in pH are meaningful, but ratios of
pH values are not.

# **3) Data Preparation**

We needed to change the delimiter to “;” when importing data and we
removed extra spaces and tabs around unquoted values. We also hid the
import summary we see to take out unnecessary information.

We then added a new column to each dataset called ‘color’ where its
either red or white. Then we joined the dataset, one on top of the other
since they have the same columns.

The two datasets of red wine and white wine were combined into one
larger dataset, but the color variable was re-added to distinguish color
types. This variable is already established on the wine quality’s
website via a variable type table. Combining these allows us to see
whether our hypotheses hold true, regardless of wine color. Outliers
were not removed from the dataset. Outliers were considered before
combining the sets of red wine and white wine, because both colors may
have varying definitions of what an “outlier” means.

# **4) Modeling+Evaluating**

## **Basic EDA**

Summary statistics using red wine. Tells us about the ranges,
means/medians, and NAs of red wine. As the table below shows, there are
no NAs for red wine. Residual sugar, chlorides, free sulfur dioxide, and
total sulfur dioxide seem to have a more erratic jump to the max from
the 3rd quartile. It does not mean we need to get rid of such data, but
it could help us understand the boxplots or distribution of each
feature, respective of its color.

    ##  fixed acidity   volatile acidity  citric acid    residual sugar  
    ##  Min.   : 4.60   Min.   :0.1200   Min.   :0.000   Min.   : 0.900  
    ##  1st Qu.: 7.10   1st Qu.:0.3900   1st Qu.:0.090   1st Qu.: 1.900  
    ##  Median : 7.90   Median :0.5200   Median :0.260   Median : 2.200  
    ##  Mean   : 8.32   Mean   :0.5278   Mean   :0.271   Mean   : 2.539  
    ##  3rd Qu.: 9.20   3rd Qu.:0.6400   3rd Qu.:0.420   3rd Qu.: 2.600  
    ##  Max.   :15.90   Max.   :1.5800   Max.   :1.000   Max.   :15.500  
    ##    chlorides       free sulfur dioxide total sulfur dioxide    density      
    ##  Min.   :0.01200   Min.   : 1.00       Min.   :  6.00       Min.   :0.9901  
    ##  1st Qu.:0.07000   1st Qu.: 7.00       1st Qu.: 22.00       1st Qu.:0.9956  
    ##  Median :0.07900   Median :14.00       Median : 38.00       Median :0.9968  
    ##  Mean   :0.08747   Mean   :15.87       Mean   : 46.47       Mean   :0.9967  
    ##  3rd Qu.:0.09000   3rd Qu.:21.00       3rd Qu.: 62.00       3rd Qu.:0.9978  
    ##  Max.   :0.61100   Max.   :72.00       Max.   :289.00       Max.   :1.0037  
    ##        pH          sulphates         alcohol         quality     
    ##  Min.   :2.740   Min.   :0.3300   Min.   : 8.40   Min.   :3.000  
    ##  1st Qu.:3.210   1st Qu.:0.5500   1st Qu.: 9.50   1st Qu.:5.000  
    ##  Median :3.310   Median :0.6200   Median :10.20   Median :6.000  
    ##  Mean   :3.311   Mean   :0.6581   Mean   :10.42   Mean   :5.636  
    ##  3rd Qu.:3.400   3rd Qu.:0.7300   3rd Qu.:11.10   3rd Qu.:6.000  
    ##  Max.   :4.010   Max.   :2.0000   Max.   :14.90   Max.   :8.000  
    ##        color     
    ##  Length   :1599  
    ##  N.unique :   1  
    ##  N.blank  :   0  
    ##  Min.nchar:   3  
    ##  Max.nchar:   3  
    ## 

    ##        fixed acidity     volatile acidity          citric acid 
    ##                    0                    0                    0 
    ##       residual sugar            chlorides  free sulfur dioxide 
    ##                    0                    0                    0 
    ## total sulfur dioxide              density                   pH 
    ##                    0                    0                    0 
    ##            sulphates              alcohol              quality 
    ##                    0                    0                    0 
    ##                color 
    ##                    0

Summary statistics using white wine. Tells us about the ranges,
means/medians, and NAs of white wine. As the table below shows, there
are no NAs for white wine. The jump from the 3rd quartile to the max
seems to be the same as red wine.

    ##  fixed acidity    volatile acidity  citric acid     residual sugar  
    ##  Min.   : 3.800   Min.   :0.0800   Min.   :0.0000   Min.   : 0.600  
    ##  1st Qu.: 6.300   1st Qu.:0.2100   1st Qu.:0.2700   1st Qu.: 1.700  
    ##  Median : 6.800   Median :0.2600   Median :0.3200   Median : 5.200  
    ##  Mean   : 6.855   Mean   :0.2782   Mean   :0.3342   Mean   : 6.391  
    ##  3rd Qu.: 7.300   3rd Qu.:0.3200   3rd Qu.:0.3900   3rd Qu.: 9.900  
    ##  Max.   :14.200   Max.   :1.1000   Max.   :1.6600   Max.   :65.800  
    ##    chlorides       free sulfur dioxide total sulfur dioxide    density      
    ##  Min.   :0.00900   Min.   :  2.00      Min.   :  9.0        Min.   :0.9871  
    ##  1st Qu.:0.03600   1st Qu.: 23.00      1st Qu.:108.0        1st Qu.:0.9917  
    ##  Median :0.04300   Median : 34.00      Median :134.0        Median :0.9937  
    ##  Mean   :0.04577   Mean   : 35.31      Mean   :138.4        Mean   :0.9940  
    ##  3rd Qu.:0.05000   3rd Qu.: 46.00      3rd Qu.:167.0        3rd Qu.:0.9961  
    ##  Max.   :0.34600   Max.   :289.00      Max.   :440.0        Max.   :1.0390  
    ##        pH          sulphates         alcohol         quality     
    ##  Min.   :2.720   Min.   :0.2200   Min.   : 8.00   Min.   :3.000  
    ##  1st Qu.:3.090   1st Qu.:0.4100   1st Qu.: 9.50   1st Qu.:5.000  
    ##  Median :3.180   Median :0.4700   Median :10.40   Median :6.000  
    ##  Mean   :3.188   Mean   :0.4898   Mean   :10.51   Mean   :5.878  
    ##  3rd Qu.:3.280   3rd Qu.:0.5500   3rd Qu.:11.40   3rd Qu.:6.000  
    ##  Max.   :3.820   Max.   :1.0800   Max.   :14.20   Max.   :9.000  
    ##        color     
    ##  Length   :4898  
    ##  N.unique :   1  
    ##  N.blank  :   0  
    ##  Min.nchar:   5  
    ##  Max.nchar:   5  
    ## 

    ##        fixed acidity     volatile acidity          citric acid 
    ##                    0                    0                    0 
    ##       residual sugar            chlorides  free sulfur dioxide 
    ##                    0                    0                    0 
    ## total sulfur dioxide              density                   pH 
    ##                    0                    0                    0 
    ##            sulphates              alcohol              quality 
    ##                    0                    0                    0 
    ##                color 
    ##                    0

Since quality is an ordinal type variable with ±1 discrete steps in
values, finding a regression on a correlation plot would present
difficulties –especially given the small range of quality values (3 to
9). Instead, the independent variables were compared using a series of
box plots assigned to each present quality value. Firstly, a box plot
was constructed to compare quality distribution for all possible
independent variables. This helps identify the variables of interest
that can lead to a hypothetical investigation. This also identifies the
outliers for both red and white wine. These box plots were divided
further by their quality rating (i.e, a quality score of 3 has its own
plot vs. the intended variable. Same with 4, 5, 6, …). The median can be
used to visually assess the direction of the relationship between wine
quality and a desired independent variable.

![](images/wine-boxplots-1.png)<!-- -->![](images/wine-boxplots-2.png)<!-- -->![](images/wine-boxplots-3.png)<!-- -->![](images/wine-boxplots-4.png)<!-- -->![](images/wine-boxplots-5.png)<!-- -->![](images/wine-boxplots-6.png)<!-- -->![](images/wine-boxplots-7.png)<!-- -->![](images/wine-boxplots-8.png)<!-- -->![](images/wine-boxplots-9.png)<!-- -->![](images/wine-boxplots-10.png)<!-- -->![](images/wine-boxplots-11.png)<!-- -->

Box plots zoomed in to top whisker to get a better idea of what the
distribtuion of each one looks like. Used Coord-Cartesian to not remove
the data, we just want to zoom in.

![](images/wine-boxplots-zoomed-1.png)<!-- -->![](images/wine-boxplots-zoomed-2.png)<!-- -->![](images/wine-boxplots-zoomed-3.png)<!-- -->![](images/wine-boxplots-zoomed-4.png)<!-- -->![](images/wine-boxplots-zoomed-5.png)<!-- -->![](images/wine-boxplots-zoomed-6.png)<!-- -->![](images/wine-boxplots-zoomed-7.png)<!-- -->![](images/wine-boxplots-zoomed-8.png)<!-- -->![](images/wine-boxplots-zoomed-9.png)<!-- -->![](images/wine-boxplots-zoomed-10.png)<!-- -->![](images/wine-boxplots-zoomed-11.png)<!-- -->

One big takeaway from the box plots is: alcohol has a similar upward
trend with quality for both red and white wine. We still look at the two
colors separately since similar trends do not necessarily mean the
relationships are the same.

Another takeaway that leads us to our hypothesis test is: Higher
Sulphate levels seem to be associated with higher quality red wines.
Sulphate levels don’t seem to change too much across the different
quality levels of white wine.

We also used these box plots to check for monotonic relationships by
looking at whether the medians generally increase or decrease as quality
increases. Alcohol shows an overall upward trend for both colors,
sulphates show an upward trend for red wine, and volatile acidity shows
a downward trend for red wine. White wine sulphates do not show as clear
of a trend. Not every variable has to follow a straight line, but if the
direction changes across quality levels, Spearman’s rho may not capture
the relationship well. We interpret those variables with caution,
especially at quality levels with fewer observations.

## **Hypothesis test**

Our question becomes: **Is there a relationship between sulphate
concentration and wine quality, and does the observed relationship seem
stronger for red wines than for white wines?**

Based off our research, a Spearman rank correlation test is a
nonparametric test that works well because our wine quality is ordinal
and Sulphate concentration is numerical. Neither variable has to be
normally distributed, and the relationship does not have to be linear.
We use a two-sided test because we do not have enough research to
justify testing only a positive relationship.

Our hypothesis for each wine color is: H0: rho = 0 and Ha: rho != 0.

H0 is hypothesizing that the population Spearman correlation between
sulphate concentration and wine quality is zero.

Ha is hypothesizing that the population Spearman correlation is not
zero.

We also want to look at the other independent variables and their
relationships with quality. Since we are testing 11 variables for each
of the two wine colors, we have 22 hypothesis tests. Using a
significance level of 0.05 for each test increases our chances of making
a Type I error across all the tests. We use the Bonferroni correction,
dividing 0.05 by 22, giving us an adjusted significance level of about
0.00227. We compare the original p-values to this adjusted significance
level.

Now we created a loop to go over each independent variable+quality and
compare monotonic relationships, including sulphates for both red and
white wine.

| color | variable             |     rho | p_value   | significant |
|:------|:---------------------|--------:|:----------|:------------|
| red   | fixed acidity        |  0.1141 | 4.801e-06 | Yes         |
| red   | volatile acidity     | -0.3806 | \< 1e-16  | Yes         |
| red   | citric acid          |  0.2135 | \< 1e-16  | Yes         |
| red   | residual sugar       |  0.0320 | 0.20025   | No          |
| red   | chlorides            | -0.1899 | 1.883e-14 | Yes         |
| red   | free sulfur dioxide  | -0.0569 | 0.02288   | No          |
| red   | total sulfur dioxide | -0.1967 | 2.046e-15 | Yes         |
| red   | density              | -0.1771 | 9.918e-13 | Yes         |
| red   | pH                   | -0.0437 | 0.08085   | No          |
| red   | sulphates            |  0.3771 | \< 1e-16  | Yes         |
| red   | alcohol              |  0.4785 | \< 1e-16  | Yes         |
| white | fixed acidity        | -0.0845 | 3.183e-09 | Yes         |
| white | volatile acidity     | -0.1966 | \< 1e-16  | Yes         |
| white | citric acid          |  0.0183 | 0.19956   | No          |
| white | residual sugar       | -0.0821 | 8.822e-09 | Yes         |
| white | chlorides            | -0.3145 | \< 1e-16  | Yes         |
| white | free sulfur dioxide  |  0.0237 | 0.09703   | No          |
| white | total sulfur dioxide | -0.1967 | \< 1e-16  | Yes         |
| white | density              | -0.3484 | \< 1e-16  | Yes         |
| white | pH                   |  0.1094 | 1.656e-14 | Yes         |
| white | sulphates            |  0.0333 | 0.01971   | No          |
| white | alcohol              |  0.4404 | \< 1e-16  | Yes         |

Two-sided Spearman tests (Bonferroni significance level = 0.00227)

The Spearman correlation is a number between -1 and 1. For red wine,
sulphates have a rho of about 0.3771. This tells us that there is a weak
to moderate positive trend between sulphates and quality. Our very small
p-value is below the adjusted significance level, so we reject the null
hypothesis. For white wine, our rho is about 0.0333, which tells us that
there is almost no correlation. Its two-sided p-value is about 0.0197,
which is above our adjusted significance level, so we fail to reject the
null hypothesis. The observed relationship is stronger for red wine, but
we did not run a separate test to determine whether the two correlations
are statistically different. However, it’s important to understand that
correlation does not mean causation.

We can conclude that alcohol has a higher Spearman rho for both colors
(red: 0.4785, white: 0.4404) than red wine’s sulphate Spearman rho.
Alcohol has a stronger monotonic relationship with quality for both
colors, and both correlations are statistically significant after the
Bonferroni correction. Looking back at the alcohol-quality box plot, the
trend is easier to observe when quality is higher than level 5. Whereas,
sulphate’s correlation in red wine quality was immediately noticeable
even in lower qualities. Not all correlations in our table are
statistically significant. Only the variables marked Yes meet our
adjusted significance level.

However, another variable that stood out in red wine is volatile
acidity. Red wine has a negative weak to moderate correlation with
volatile acidity. It’s barely higher than red wine’s sulphate
correlation in magnitude. Spearman’s rho value for red wine supports the
downward trend in the boxplot. Using a two-sided test, its p-value is
below our adjusted significance level, so the negative correlation is
statistically significant. This also goes back to our research on how
high levels of volatile acidity can create an unpleasant vinegar smell.

## **Conclusion**

The wine producer should look at alcohol levels as an indicator of the
quality of both wines. They should also look at sulphates and volatile
acidity as secondary indicators for red wine. Sulphates do not show
enough of a relationship with white wine quality to make the same
recommendation for white wine. These relationships do not mean that
changing any one variable will necessarily improve wine quality,
especially since our research suggests that the balance between
different characteristics is important.
