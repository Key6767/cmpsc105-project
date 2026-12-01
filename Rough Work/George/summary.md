# Investigation 1: Setting the Target

## Part A: Funding Goal Statistics

I focused on the **Games** category and filtered the dataset to include campaigns with USD funding goals and either successful or failed outcomes. This resulted in **16,617 campaigns**, consisting of 7,445 successful and 9,172 failed campaigns.

| Statistic | Failed Campaigns | Successful Campaigns |
| --- | ---: | ---: |
| Number of campaigns | 9,172 | 7,445 |
| Mean goal | $71,898.32 | $17,028.63 |
| Median goal | $10,000.00 | $5,000.00 |
| Variance | 2.307295 × 10¹² | 4.508680 × 10⁹ |

The mean funding goal for failed campaigns is much higher than that of successful campaigns. However, the difference between the mean and median suggests that a relatively small number of campaigns with extremely high funding goals are pulling the averages upward.

The variance is also substantially higher among failed campaigns, indicating much greater variation in their funding targets.

For a founder, this demonstrates the danger of using a few highly publicized, million-dollar Kickstarter projects as a guide when setting a funding target. The median is a more useful measure of a typical campaign's funding goal because it is less affected by extreme values.

## Part B: How Much Successful Campaigns Actually Raise

I examined the total pledged amounts for the **7,445 successful Games campaigns** and calculated the following percentiles:

| Percentile | Total Pledged |
| --- | ---: |
| 25th percentile | $4,053.56 |
| 50th percentile (Median) | $11,236.77 |
| 75th percentile | $32,921.00 |

The results show that 75% of successful campaigns raised $32,921 or less.

The manufacturer requires at least $50,000 to start a production line. Out of the 7,445 successful campaigns, only **1,331 campaigns (17.88%)** raised at least $50,000. The remaining **82.12%** did not reach this threshold.

This suggests that even successful independent Games projects generally raise relatively modest amounts. A campaign reaching its funding goal does not necessarily mean it has raised enough money to support large-scale production.

These findings highlight the importance of setting funding targets based on realistic expectations rather than exceptional Kickstarter campaigns. The manufacturer should consider the typical funding levels of comparable Games projects when evaluating production plans. A successful campaign alone should not be treated as evidence that sufficient funds are available for large-scale production.

## Data Limitations and Assumptions

This analysis focuses only on the Games category and USD-denominated campaigns to make the $50,000 comparison meaningful. Canceled, live, and other campaign outcomes were excluded from the successful-versus-failed comparison.

The original dataset also contained extra columns and some suspiciously formatted records. The results are based on the filtered dataset used in the analysis, so possible CSV parsing issues should be considered when interpreting the findings. The results describe associations and patterns in the dataset rather than proving that a particular funding goal causes a campaign to succeed or fail.