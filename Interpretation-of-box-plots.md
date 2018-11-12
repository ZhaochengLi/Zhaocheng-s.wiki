**Credits to [Towards Data Science](https://towardsdatascience.com/understanding-boxplots-5e2df7bcbd51)** efforts for interpreting.
#### Introduction to box plots
The box plot is aim to reveal the distributional characteristics of  a set of data, in general speaking. This article will consist:
- [What is a Boxplot](#what-is-a-boxplot)
- [Understanding the anatomy of a boxplot by comparing a boxplot against the probability density function for a normal distribution](#boxplot-on-a-normal-distribution)
- [Make and interpret the boxplots in Python](#make-and-interpret-the-boxplots-in-python)
#### Abstract
As the graph is shown, a boxplot is a standardized way of displaying the distribution of data based on a five number summary:
- minimum
- first quartile(Q1)
- median
- third quartile(Q2)
- maximum

It can tell you 
- about your outliers and what their values are. Also,
- about if your data is symmetrical,
- how tightly is your data is grouped,
- if and how your data is skewed.

#### What is a Boxplot?
As the data science develops, we find that we always need more information than the measures of **central tendency**, i.e., median, mean, and mode.

Instead, we need more information about the **variability** or **dispersion** of the data. A boxplot gives a good indication of how the values in the data are spread out. It has its own advantage when comparing to a **histogram** or **density plot**, it takes less space, which is useful when comparing distributions between many groups or datasets.

the functionalities of number summaries are listed below.

number summary | description
---------------|------------
median (Q2/50th percentile)|the middle value of the dataset
first quartile(Q1/25th percentile)|the middle number between the smallest number(not the "minimum") and the median of the dataset.
third quartile(Q3/75th percentile)|the middle value between the median and the highest(not the "maximum") of the dataset.
interquartile range(IQR)|25th to the 75th percentile.
whiskers(shown in blue)||
outliers(shown as green circles)||
"maximum"|Q3+1.5*IQR
"minimum"|Q1-1.5*IQR

#### Boxplot on a Normal Distribution
Observing the comparison between the boxplot and the pdf for a normal distribution, we can illustrate the definitions remaining unanswered.
- how outliers (for normal distribution) .7% of the data.
- what are "maximum" and "minimum".
##### subsection: Probability density function (PDF)
PDF is used to specify the probability of the **random variable falling within a particular range of values**, as opposed to taking on any one value. This probability is given by the integral of this variable's PDF over that range --- that is, it is given by the area under the density function but above the horizontal axis and between the lowest and greatest values of the range.
