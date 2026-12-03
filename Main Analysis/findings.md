# Kickstarter Campaign Analysis: Findings and Reflection

## Summary:

This project examined how Kickstarter campaign characteristics relate to
campaign outcomes and the amount of money campaigns raise. Across the
investigations, we focused on three practical questions:

1.  What can successful Games campaigns tell a manufacturer about
    realistic funding expectations?
2.  Do campaigns lasting 45--60 days raise more money, on average, than
    campaigns lasting 30 days or fewer?
3.  Do funding-goal ranges associated with higher success rates differ
    across Kickstarter categories?

The central finding is that **a campaign's statistical success is not
the same as financial sufficiency**. Lower funding goals were associated
with higher observed success rates in most categories, but campaigns
with smaller goals also tended to raise less money. Longer campaigns had
a higher mean pledged amount than shorter campaigns, but their median
was lower, and the mean difference became very small after the most
extreme campaigns were excluded. Finally, the relationship between a
campaign's goal and the amount pledged was highly dependent on outcome:
it was moderate and positive among successful campaigns, but almost
nonexistent among failed campaigns.

Taken together, the results caution creators against using exceptional
campaigns or pooled averages as straightforward models for their own
projects. Funding decisions should be based on realistic production
needs and comparisons with campaigns in the same category or
subcategory.

## 1. Project Context and Data:

The unit of observation is an individual Kickstarter campaign. Each row
represents one campaign, with fields describing characteristics such as
its funding goal, amount pledged, number of backers, country, launch
date, deadline, category, and final status.

The project began with exploratory analysis of campaign outcomes,
duration, funding goals, countries, and launch months. We then developed
three more focused investigations. These later investigations used more
carefully defined subsets of the dataset, depending on the question
being asked.

### Data preparation and cleaning:

The initial file presented several data-quality problems. The first
exploratory pass contained many missing values, and the columns appeared
as integer positions rather than descriptive field names. The initial
cleaning approach removed missing rows and promoted the first data row
to the column-header row.

As the project became more specific, we found that the CSV had
additional structural problems that could not be addressed reliably by
simply dropping missing values. The file contained four extra trailing
columns and some records with shifted fields. For the category-level
funding-goal investigation, the data was therefore read with
`csv.reader` using the `cp1252` encoding, the 13 named campaign fields
were retained, and records with unrecognized campaign states or shifted
fields were excluded.

The later category-level analysis applied the following requirements:

-   Campaign state had to be recognized.
-   Funding goal had to be finite and greater than zero.
-   Pledged amount had to be finite and nonnegative.
-   Category information had to be present.
-   Only USD campaigns were retained for comparisons using
    dollar-denominated goal ranges.
-   Successful and failed campaigns formed the main outcome comparison;
    other outcomes were excluded from that main analysis.

The cleaning summary for the category-level investigation was:

| Cleaning step | Campaigns |
| --- | --- |
| Original campaigns | 323,750 |
| Removed: unrecognized state / shifted fields | 632 |
| Removed: non-USD campaigns | 62,820 |
| Removed: invalid required amounts or categories | 0 |
| Removed from main analysis: other outcomes | 30,781 |
| Final successful/failed USD campaigns | 229,517 |


The final sample contained **95,850 successful** and **133,667 failed**
campaigns, across **15 main categories** and **158 distinct subcategory
labels**. There were no duplicate campaign IDs in this sample.

The separate campaign-duration investigation began with 319,328 cleaned
records and removed seven records with malformed dates, leaving 319,321.
Its analysis compared 205,310 short campaigns with 56,075 long
campaigns. These counts differ from the category-level investigation
because each investigation applies filters relevant to its own research
question. They should not be treated as if they describe one identical
analysis sample.

### Important measurement choices:

For the funding-goal range investigation, the analysis retained USD
campaigns because the dataset had a converted pledged column but no
corresponding converted funding-goal column. Combining original goals
across currencies would make dollar-based ranges incomparable.

For the campaign-duration investigation, short campaigns were defined as
lasting 30 days or fewer, while long campaigns lasted from 45 through 60
days. Campaigns lasting 31--44 days and those lasting more than 60 days
were not part of this comparison. In particular, 5,126 campaigns longer
than 60 days were excluded from the long-campaign group.

These choices make the comparisons more interpretable, but they also
limit the population to which the findings apply.


## 2. Findings:

## Investigation 1: Setting a Realistic Funding Target:

### Research focus:

The first investigation focused on the Games category and asked what
historical funding patterns can tell a manufacturer evaluating
independent projects. The analysis used USD-denominated Games campaigns
with either a successful or failed outcome.

This produced **16,617 campaigns**:

-   7,445 successful campaigns
-   9,172 failed campaigns

### Funding goals among successful and failed campaigns:

| Statistic | Failed Campaigns | Successful Campaigns |
| --- | ---: | ---: |
| Number of campaigns | 9,172 | 7,445 |
| Mean goal | $71,898.32 | $17,028.63 |
| Median goal | $10,000.00 | $5,000.00 |
| Variance | 2.307295 × 10¹² | 4.508680 × 10⁹ |

Failed campaigns had a much higher average funding goal than successful
campaigns. However, the means are substantially higher than the medians
in both groups, especially among failed campaigns. This indicates that a
relatively small number of campaigns with exceptionally high goals pull
the averages upward.

The median is therefore a more useful description of a typical
campaign's goal in this dataset. The much larger variance among failed
campaigns also indicates that their funding targets were more dispersed.

**Interpretation:** A manufacturer or creator should be cautious about
treating highly publicized, million-dollar campaigns as typical
examples. A few unusually ambitious campaigns can make average funding
goals appear much higher than the targets used by most projects.
Comparing medians and similar campaigns is more informative than relying
on the mean alone.

### How much do successful Games campaigns raise?:

Among the 7,445 successful Games campaigns, pledged amounts had the
following distribution:

| Percentile | Total Pledged |
| --- | ---: |
| 25th percentile | $4,053.56 |
| 50th percentile (Median) | $11,236.77 |
| 75th percentile | $32,921.00 |

The manufacturer in this scenario requires at least **\$50,000** to
begin a production line. Only **1,331 of the 7,445 successful campaigns
(17.88%)** reached or exceeded that threshold. The remaining **82.12%**
did not.

![Investigation 1, Part B: Games campaign funding analysis](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9f2364bef7fdb321fb0f60c3cff7ec0bf7ee8b59/Process%20Work/George/investigation1_partB.png)

**Interpretation:** Reaching a Kickstarter funding goal does not
necessarily mean that a project has raised enough money for large-scale
production. Most successful Games campaigns in this sample raised less
than the manufacturer's $50,000 threshold. A manufacturer should
therefore distinguish between platform-defined campaign success and the
amount required to make production feasible.

This analysis does not establish that the $50,000 threshold is
appropriate for every Games project. It is the production requirement
specified in the project scenario.


## Investigation 2: The Campaign Length Myth:

### Research question:

Does running a longer Kickstarter campaign produce more pledged funding?

We compared two groups:

-   **Short campaigns:** 30 days or fewer.
-   **Long campaigns:** 45--60 days.

The null and alternative hypotheses were:

$$H_0: \mu_{long} = \mu_{short}$$
$$H_A: \mu_{long} > \mu_{short}$$

The null hypothesis states that the population mean pledged amount is
equal for the two duration groups. The alternative hypothesis states
that the mean pledged amount is higher for long campaigns.


	
### Summary Statistics Comparison:

| Metric | Short Campaigns (30 days) | Long Campaigns (45–60 days) |
| :--- | :---: | :---: |
| **Count** | 205,310 | 56,075 |
| **Mean (Average)** | $6,268.75 | $7,781.08 |
| **Standard Deviation (Std)** | $56,655.34 | $92,167.76 |
| **Minimum** | $0.00 | $0.00 |
| **25th Percentile** | $20.00 | $10.00 |
| **50th Percentile (Median)** | $460.00 | $255.00 |
| **75th Percentile** | $3,150.00 | $2,500.00 |
| **Maximum** | $8,782,571.99 | $13,285,226.36 |


The observed difference in mean pledged amounts was:

Observed difference= $$\bar{x}_{long}-\bar{x}_{short}$$

---
![Comparative funding statistics for short and long
campaigns](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9fae798b07e5b7887b3185671d09d2c27e94b0d8/Main%20Analysis/Graphs/Comparativefundingstats.png)

The mean is higher for long campaigns, but the median is lower: \$255
compared with $460 for short campaigns. The 25th and 75th percentiles
are also lower for the long-campaign group. This contrast suggests that
the higher long-campaign mean is not representative of the typical
campaign. Very large pledges have a substantial influence on the
average.

### Randomization test:

We used a randomization procedure to assess whether a difference in
means as large as the observed $1,512.33 would be unusual under the
null hypothesis.

The initial simulation used 5,000 repetitions and produced a p-value of
approximately 0.00020. We then increased the simulation count to
**20,000**. In the second simulation, none of the 20,000 simulated
differences was as large as or larger than the observed difference.
Using the plus-one correction, the estimated p-value was:

$$\alpha=0.05\:$$

$$p=0.0001999600079984003<0.05$$


At a significance level of $$ \alpha=0.05 $$ this result is
statistically significant. We reject the null hypothesis in favor of the
alternative: the data provides evidence that the mean pledged amount is
higher for the 45--60-day group than for the group lasting 30 days or
fewer.

![Randomization distribution from 20,000
simulations](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9fae798b07e5b7887b3185671d09d2c27e94b0d8/Main%20Analysis/Graphs/RandomizationDistribution20ksims.png)

### Interpretation and practical meaning:

The test identifies a difference in **means**, not a general advantage
for the typical long campaign. The long-campaign group has a lower
median pledged amount, and a sensitivity check that temporarily excluded
the top 1% of campaigns in each group reduced the mean difference from
approximately $1,512 to approximately \$108.

This is an important distinction. A small number of exceptionally funded
campaigns can produce a statistically detectable difference in averages
even when the middle of the distribution does not show the same pattern.

The randomization procedure also relies on an exchangeability assumption
under the null. Kickstarter funding is highly skewed, and campaigns may
differ in category, audience, marketing, and other characteristics. The
test does not isolate campaign duration as the cause of the funding
difference.

**Conclusion:** Longer campaigns in this comparison had a higher average
pledged amount, but they did not have a higher median. The result does
not justify automatically extending a campaign to 45--60 days. Creators
should consider the likely audience, marketing strategy, project
category, and campaign characteristics rather than assuming that more
time alone will generate more funding.



## Investigation 3: Identifying Realistic Funding Goals Across Categories:

### Research question:

Is there an ideal funding-goal range for each Kickstarter category?

To investigate this, campaigns were grouped by main category and
funding-goal range. We compared success rates, pledged amounts, and the
distribution of goals among successful campaigns.

The analysis used the original `goal` and `pledged` columns for USD
campaigns. It retained valid outliers rather than removing them simply
because they were extreme.

### Funding-goal ranges and success-rate definition:

The seven funding-goal ranges were:

1.  Greater than \$0 through \$1,000
2.  Greater than \$1,000 through \$5,000
3.  Greater than \$5,000 through \$10,000
4.  Greater than \$10,000 through \$25,000
5.  Greater than \$25,000 through \$50,000
6.  Greater than \$50,000 through \$100,000
7.  Greater than \$100,000

The lower endpoint of each interval is excluded and the upper endpoint
is included. For example, a $5,000 goal belongs to the second range.

Success rate was defined as:

$$ Success rate = \frac{\text{successful campaigns}}
{\text{successful campaigns} + \text{failed campaigns}}
\times 100 $$

To avoid treating very small groups as strong evidence, a range was
selected as a category's highest-rate range only if it contained at
least 100 campaigns. This is a practical minimum-count rule, not a
statistical significance test.

### Which ranges had the highest observed success rates?:

| Funding-goal range | Campaigns | Success rate | Median pledged | Mean pledged |
| --- | --- | --- | --- | --- |
| $0–1,000 | 37,137 | 54.34% | $325.00 | $919.33 |
| $1,000–5,000 | 81,097 | 48.15% | $1,335.00 | $2,651.40 |
| $5,000–10,000 | 42,279 | 40.54% | $1,672.00 | $6,722.51 |
| $10,000–25,000 | 36,784 | 35.05% | $2,215.00 | $13,486.54 |
| $25,000–50,000 | 17,718 | 25.80% | $1,614.01 | $27,482.87 |
| $50,000–100,000 | 8,463 | 17.88% | $815.00 | $41,944.46 |
| Over $100,000 | 6,039 | 8.30% | $127.00 | $62,002.95 |

The 1000 range had the highest observed success rate in **14 of
the 15 main categories**. Dance was the exception, with its highest
observed rate in the greater than 1,000 range.

However, success rates varied substantially by category. In the lowest
funding range, Theater had a 75.58% success rate, while Fashion had a
34.01% rate. This means that a funding range should not be interpreted
independently of the type of project being funded.

![Success rates by main category and funding range](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9f2364bef7fdb321fb0f60c3cff7ec0bf7ee8b59/Rough%20Work/Kristian/Graphs/final_success_rates.png)

Blank heatmap cells represent groups with fewer than 100 campaigns. They
are omitted from the displayed comparison rather than being treated as
reliable estimates. The underlying analysis retains the group counts.

### Overall success rates by funding range:

| Main category | 25th percentile goal | Median goal | 75th percentile goal |
| --- | --- | --- | --- |
| Art | $800.00 | $2,200.00 | $5,000.00 |
| Comics | $1,000.00 | $3,000.00 | $6,500.00 |
| Crafts | $350.00 | $1,000.00 | $3,000.00 |
| Dance | $1,600.00 | $3,000.00 | $5,000.00 |
| Design | $2,500.00 | $8,000.00 | $20,000.00 |
| Fashion | $1,500.00 | $5,000.00 | $12,865.00 |
| Film & Video | $2,000.00 | $5,000.00 | $10,500.00 |
| Food | $2,500.00 | $7,500.00 | $15,000.00 |
| Games | $1,750.00 | $5,000.00 | $14,000.00 |
| Journalism | $1,000.00 | $3,370.00 | $9,627.25 |
| Music | $1,500.00 | $3,300.00 | $7,000.00 |
| Photography | $1,000.00 | $3,000.00 | $7,000.00 |
| Publishing | $1,000.00 | $3,000.00 | $6,500.00 |
| Technology | $3,000.00 | $10,000.00 | $30,000.00 |
| Theater | $1,500.00 | $3,000.00 | $5,000.00 |

Across all categories combined, the observed success rate decreased from
**54.34%** in the lowest funding range to **8.30%** for goals above
$100,000.

This pooled pattern is informative, but it can also reflect changes in
the mix of categories across funding ranges. The category-specific
comparisons are more relevant to a creator choosing a target for a
particular kind of project.

### Reaching a goal is not the same as raising enough:

The range with the highest success rate does not necessarily produce the
largest amount of funding. The median pledged amount across all
campaigns was $325 in the lowest goal range, compared with $2,215 in
the $10,000--$25,000 range.

![Median pledged amount by main category and funding range](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9f2364bef7fdb321fb0f60c3cff7ec0bf7ee8b59/Rough%20Work/Kristian/Graphs/final_median_pledged.png)

The chart labels show actual median pledged amounts, while the color
scale is logarithmic to make differences easier to see. The medians
include both successful and failed campaigns. Cells with fewer than 100
campaigns are blank.

This distinction matters for practical decisions. A creator who sets an
artificially low goal may improve the historical probability of reaching
that goal, but the resulting funds may be insufficient to complete the
project. A campaign should not be considered financially viable merely
because it has a relatively high chance of being marked successful.

### Typical goals among successful campaigns:

The following table shows the 25th percentile, median, and 75th
percentile of funding goals among successful campaigns in each main
category.

| Main Category | 25th Percentile Goal | Median Goal | 75th Percentile Goal |
| :--- | :---: | :---: | :---: |
| Art| $800 | $2,200 | $5,000 |
| Comics | $1,000 | $3,000 | $6,500 |
| Crafts | $350 | $1,000 | $3,000 |
| Dance | $1,600 | $3,000 | $5,000 |
| Design | $2,500 | $8,000 | $20,000 |
| Fashion | $1,500 | $5,000 | $12,865 |
| Film & Video | $2,000 | $5,000 | $10,500 |
| Food | $2,500 | $7,500 | $15,000 |
| Games | $1,750 | $5,000 | $14,000 |
| Journalism | $1,000 | $3,370 | $9,627.25 |
| Music | $1,500 | $3,300 | $7,000 |
| Photography | $1,000 | $3,000 | $7,000 |
| Publishing | $1,000 | $3,000 | $6,500 |
| Technology | $3,000 | $10,000 | $30,000 |
| Theater | $1,500 | $3,000 | $5,000 |

![Funding-goal distributions by category and outcome](https://raw.githubusercontent.com/Key6767/cmpsc105-project/9f2364bef7fdb321fb0f60c3cff7ec0bf7ee8b59/Rough%20Work/Kristian/Graphs/final_goal_distributions.png)

These quartiles describe funding goals that were common among past
successful campaigns. They are useful reference points, not guaranteed
budgets or ranges proven to maximize the probability of success. The
boxplots use a logarithmic goal axis. Extreme points are hidden in the
visualization for readability but remain in the calculations.


### Subcategory analysis and sensitivity checks:

The analysis was also repeated across **165 main-category/subcategory
pairs**, representing **158 distinct subcategory labels**. Ninety-eight
pairs had at least one funding range with 100 or more campaigns.
Sixty-seven pairs had no range meeting that minimum. The appendix in the
analysis notebook retains the full subcategory results, including groups
too small for the selection rule.

Two sensitivity checks were performed:

-   **Outcome denominator:** When canceled and suspended campaigns were
    counted as unsuccessful, the sample increased to 255,024 ended USD
    campaigns. The overall success rate decreased from 41.76% to 37.58%.
    The highest-rate range remained unchanged in all 15 main categories.
-   **Minimum sample size:** Changing the minimum group size from 100 to
    either 50 or 200 campaigns did not change the selected highest-rate
    range in any of the 15 main categories.

These checks suggest that the broad category-level pattern is stable
under the tested choices. They do not prove that the selected range is
uniquely optimal. Selecting the largest observed rate can overstate
future performance, and neighboring ranges may have similar success
rates.


### Interpretation:

The data does not establish one ideal funding range for every category.
The lowest goal range had the highest observed success rate in most
categories, but the amount raised in that range was often modest. The
best target for a creator must therefore balance two different
objectives:

1.  Setting a goal that is attainable given the campaign's audience and
    project type.
2.  Raising enough money to deliver the project responsibly.

A reasonable starting point is to calculate the minimum amount required
to complete the project, then compare that amount with the historical
outcomes of similar campaigns in the same subcategory. If the necessary
amount is far above what comparable campaigns typically raise, reducing
the scope or arranging additional funding may be more realistic than
choosing a goal that is too low to support production.

## 3. Synthesis: What the Three Investigations Tell Us:

The three investigations point toward a shared conclusion: **Kickstarter
success is multidimensional, and no single campaign variable provides a
reliable shortcut for predicting a project's outcome or financial
viability.**

First, the Games analysis showed that failed campaigns had higher mean
and median funding goals than successful campaigns, but the gap between
means and medians revealed the influence of extreme goals. It also
showed that most successful Games campaigns did not reach the \$50,000
production threshold in the project scenario. Platform success and
production readiness are therefore different measures.

Second, the duration analysis showed why averages must be interpreted
alongside medians and distributional information. Long campaigns had a
mean pledged amount about \$1,512 higher than short campaigns, and the
randomization test found this difference statistically significant. Yet
long campaigns had a lower median, and excluding the top 1% reduced the
mean difference to approximately \$108. The result is evidence of a
difference in average funding in this sample, not evidence that
extending a campaign will cause a typical creator to raise more money.

Third, the category-level analysis showed that lower goal ranges had
higher observed success rates in most categories. But lower goals also
corresponded to lower pledged medians. Category differences were
substantial, and the highest-rate range was not identical for every
category. A single pooled recommendation would therefore conceal
important differences between project types.

The broader lesson is that creators should avoid confusing **the
probability of reaching a funding goal**, **the amount pledged**, and
**the amount required to complete production**. These are related but
distinct outcomes. A campaign can reach a modest goal without raising
enough to manufacture a product; a campaign can have a high average
funding level because of a small number of exceptional projects; and a
campaign's historical success rate can vary depending on its category
and target.

## 4. Reflection on the Data-Wrangling and Analytical Process:

The project required more than calculating summary statistics and
producing charts. Our understanding of the dataset changed as we moved
from broad exploratory analysis to specific research questions. Several
assumptions and technical decisions had to be reconsidered.

### Data cleanliness was more complicated than missing values:

At the beginning, we interpreted the many `NaN` values and integer
column names as a possible download-quality issue. Dropping missing rows
and using the first row as the header made the initial analysis
possible, but this was not a complete solution. Later inspection
revealed extra trailing columns and records with shifted fields. A row
could therefore appear to contain missing values because its fields had
been parsed incorrectly, not necessarily because the original campaign
lacked information.

The category-level investigation required a structural pivot: instead of
relying on a simple dataframe import, we used `csv.reader`, selected the
13 named campaign fields, and accounted for the `cp1252` encoding. This
helped separate malformed records from valid campaigns and made the
later filtering rules more explicit.

### Different questions required different analysis samples:

One early assumption was that the project could use a single cleaned
dataset for every investigation. In practice, the research questions
required different subsets.

The Games production question needed USD campaigns and only successful
or failed outcomes. The duration question needed usable launch and
deadline dates and compared only campaigns in two specified duration
bands. The category-level goal analysis needed valid positive goals,
valid pledged amounts, recognized outcomes, nonempty categories, and USD
currency.

The resulting sample sizes were therefore different. This was not
necessarily a contradiction: each sample represented a different
analytical population. The important lesson was to state the filters and
denominators alongside each result rather than comparing counts without
considering how the data had been selected.

### Extreme values changed the story:

A major analytical breakthrough was recognizing how strongly extreme
campaigns affected means and standard deviations. The duration
investigation initially appeared to support the idea that longer
campaigns raised more money because their mean pledged amount was
higher. Comparing medians revealed the opposite pattern for the typical
campaign in the two groups. Temporarily excluding the top 1% reduced the
mean difference from approximately \$1,512 to approximately \$108.

The Games funding-goal analysis produced a similar lesson: the mean goal
among failed campaigns was much higher than the median, suggesting that
a relatively small number of unusually ambitious projects pulled the
average upward. These results reinforced the importance of reporting
medians, quartiles, and distributions alongside means.

We did not automatically remove outliers from the main analyses. Extreme
campaigns may be genuine Kickstarter projects and may be important to
understanding the platform. Instead, the duration investigation used a
sensitivity check to show how much the most extreme observations
influenced the result.

### Currency and measurement required careful decisions:

The dataset contained a converted pledged amount but did not provide a
matching converted goal amount. We therefore could not safely compare
original funding goals across currencies using common dollar ranges. The
category-level analysis was restricted to USD campaigns so that the goal
and pledged amounts could be interpreted in the same currency.

This reduced the sample size but improved comparability. It also means
the findings should not automatically be generalized to campaigns
denominated in other currencies.

### Statistical significance did not settle the practical question:

The duration randomization test produced a very small p-value. It would
have been easy to conclude that longer campaigns are simply better.
However, the median comparison and top-1% sensitivity check changed the
interpretation. The test addressed a difference in mean pledged amounts;
it did not establish that longer campaigns are more beneficial for a
typical creator or that duration causes higher funding.

The category analysis raised a related issue. We selected the highest
observed success-rate range only when it contained at least 100
campaigns, then checked whether the selected ranges changed under
minimums of 50 and 200. This made the selection rule more transparent,
but it did not turn the highest observed rate into a statistically
proven optimum. We also had to distinguish the success rate among
campaigns from the amount of money those campaigns raised.

### Debugging and visualization were part of the analysis:

The project also demonstrated that technical debugging affects the
validity and communication of findings. Incorrectly parsed columns,
malformed dates, and shifted records can alter group membership and
summary statistics. Resolving these issues required returning to the
structure of the source file rather than treating every error as a
problem with a single calculation.

Visualization choices also mattered. The funding-goal and pledged-amount
plots used symlog axes to make highly skewed values easier to inspect
while retaining the original values for correlation calculations. The
category heatmaps used a logarithmic color scale for pledged medians,
and blank cells indicated groups below the minimum sample size. These
choices improved readability, but they also needed clear explanations so
that the visual encoding was not mistaken for a change to the underlying
data.

Overall, the most important lesson from the project was that data
analysis is iterative. Initial patterns suggested questions; closer
inspection exposed data-quality and measurement issues; and sensitivity
checks changed how we interpreted the results. The strongest conclusions
came not from a single graph or p-value, but from comparing multiple
summaries and making the assumptions behind each analysis explicit.

## 5. Limitations:

The findings should be interpreted in light of several limitations:

1.  **Observational data:** The analyses identify associations and
    differences in historical campaign outcomes. They do not establish
    that changing a funding goal or campaign duration will cause a
    particular result.
2.  **Skewed funding distributions:** A small number of campaigns raised
    exceptionally large amounts. Means and standard deviations are
    sensitive to these values.
3.  **Currency restriction:** The category-level funding-goal analysis
    used USD campaigns because a converted goal field was unavailable.
    Results may differ for campaigns in other currencies.
4.  **Different sample definitions:** The investigations used different
    filters and sample sizes. Their results apply to their respective
    analytical subsets.
5.  **Unmeasured factors:** The dataset does not directly measure
    production costs, profit, product quality, marketing effort,
    audience size, delivery performance, or customer satisfaction. These
    factors may help explain campaign outcomes.
6.  **Time and platform context:** The analysis describes the historical
    data available to the project and should not be treated as a
    forecast of current Kickstarter performance.
7.  **Category-level selection:** The highest observed success-rate
    range is descriptive. The analysis does not establish that
    differences between neighboring ranges are statistically significant
    or that the selected range is optimal for future campaigns.


## 6. Final Conclusion:

Our analysis suggests that realistic Kickstarter planning requires more
than choosing a low funding goal or extending a campaign's duration.
Successful campaigns do not necessarily raise enough to support
production, and a high average pledged amount does not necessarily
describe the experience of a typical creator. Funding-goal patterns also
vary across categories, making comparisons with similar projects more
useful than relying on platform-wide averages.

For creators, the most defensible approach is to begin with the actual
resources required to deliver the project, then evaluate that target
against historical outcomes in the relevant category and subcategory.
Success rates can help describe the likelihood of reaching a goal, while
pledged medians and quartiles help describe the funding levels campaigns
have historically achieved. Neither measure alone guarantees that a
project is financially viable.

For our team, the project demonstrated that careful data analysis
depends on inspecting the structure and meaning of the data, documenting
sample definitions, testing the influence of outliers, and interpreting
statistical results in context. The most important outcome was not a
universal formula for Kickstarter success, but a more cautious and
evidence-based understanding of what campaign data can -and
cannot- tell us.
