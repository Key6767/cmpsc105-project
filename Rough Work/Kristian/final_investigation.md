# Investigation 3: Identifying Realistic Funding Goals

**Name:** Kristian Janci

**Research Question:** Is there an ideal funding-goal range for each Kickstarter category?

## Part A: Data and Definitions

I grouped campaigns by category and funding-goal range, then compared success rates, pledged amounts, and the distribution of successful funding goals. I used the project's local `kickstarter.csv`, the same source used in our earlier investigations.

I kept USD campaigns so goals and pledges are in the same currency. The file has a converted pledged column but no converted goal column, so combining original goals from different currencies would not give comparable dollar ranges. I used the original `goal` and `pledged` columns within USD campaigns.

The CSV includes four extra trailing columns and some records with shifted fields. I loaded it with `csv.reader` and `cp1252`, kept the 13 named campaign fields, and excluded unrecognized campaign states. I converted the amounts to numeric values and required finite positive goals, finite nonnegative pledges, and nonempty categories. Valid outliers remained. I did not drop campaigns for unrelated missing fields.

| Cleaning step | Campaigns |
| --- | --- |
| Original campaigns | 323,750 |
| Removed: unrecognized state / shifted fields | 632 |
| Removed: non-USD campaigns | 62,820 |
| Removed: invalid required amounts or categories | 0 |
| Removed from main analysis: other outcomes | 30,781 |
| Final successful/failed USD campaigns | 229,517 |

The final main sample contains **95,850 successful** and **133,667 failed** campaigns, covering **15 main categories** and **158 subcategories**. There are **0 duplicate campaign IDs** in this sample.

I defined success rate as:

**Success rate = successful campaigns / (successful + failed campaigns) × 100.**

The ranges are greater than $0 through $1,000, greater than $1,000 through $5,000, greater than $5,000 through $10,000, greater than $10,000 through $25,000, greater than $25,000 through $50,000, greater than $50,000 through $100,000, and above $100,000. The lower endpoint is excluded and the upper endpoint is included. For example, a $5,000 goal is in the second range.

I only selected a highest-rate range if it had at least **100 campaigns**. This is a practical sample-size rule, not a significance test. Ties favor the larger sample and then the lower goal range. The notebook retains all observed groups and shows their counts, even when they do not qualify for selection.

## Part B: Which Ranges Have the Highest Success Rates?

| Main category | Highest-rate range | Campaigns in range | Success rate | Median pledged: all in range | Median pledged: successful in range |
| --- | --- | --- | --- | --- | --- |
| Art | $0–1,000 | 4,889 | 55.78% | $301.00 | $781.00 |
| Comics | $0–1,000 | 1,387 | 74.04% | $760.00 | $1,054.00 |
| Crafts | $0–1,000 | 1,852 | 40.93% | $105.00 | $809.50 |
| Dance | $1,000–5,000 | 1,565 | 73.48% | $2,515.00 | $3,131.50 |
| Design | $0–1,000 | 1,597 | 58.23% | $451.00 | $1,200.50 |
| Fashion | $0–1,000 | 1,985 | 34.01% | $81.00 | $1,000.00 |
| Film & Video | $0–1,000 | 5,386 | 56.18% | $385.00 | $860.12 |
| Food | $0–1,000 | 2,020 | 37.87% | $30.00 | $700.00 |
| Games | $0–1,000 | 2,410 | 62.99% | $621.83 | $1,528.00 |
| Journalism | $0–1,000 | 530 | 35.66% | $55.00 | $722.00 |
| Music | $0–1,000 | 6,481 | 59.93% | $510.00 | $940.17 |
| Photography | $0–1,000 | 1,384 | 47.18% | $195.00 | $785.00 |
| Publishing | $0–1,000 | 4,259 | 50.50% | $270.00 | $850.00 |
| Technology | $0–1,000 | 1,161 | 46.94% | $156.00 | $1,155.00 |
| Theater | $0–1,000 | 1,376 | 75.58% | $664.00 | $880.00 |

The lowest range has the highest observed success rate in **14 of 15 main categories**. Dance is the exception, with a **73.48%** success rate above $1,000 through $5,000. The low-range rate also varies considerably by category: Theater is at **75.58%**, while Fashion is at **34.01%**.

![Success rates by main category and funding range](Graphs/final_success_rates.png)

The heatmap shows each main category across the same ranges. Blank cells contain fewer than 100 campaigns, so a small group is not presented as strong evidence of a favorable range. The notebook displays the corresponding sample sizes.

Across all categories combined:

| Funding-goal range | Campaigns | Success rate | Median pledged | Mean pledged |
| --- | --- | --- | --- | --- |
| $0–1,000 | 37,137 | 54.34% | $325.00 | $919.33 |
| $1,000–5,000 | 81,097 | 48.15% | $1,335.00 | $2,651.40 |
| $5,000–10,000 | 42,279 | 40.54% | $1,672.00 | $6,722.51 |
| $10,000–25,000 | 36,784 | 35.05% | $2,215.00 | $13,486.54 |
| $25,000–50,000 | 17,718 | 25.80% | $1,614.01 | $27,482.87 |
| $50,000–100,000 | 8,463 | 17.88% | $815.00 | $41,944.46 |
| Over $100,000 | 6,039 | 8.30% | $127.00 | $62,002.95 |

Overall success decreases from **54.34%** in the lowest range to **8.30%** above $100,000. This pooled comparison can also reflect changes in the mix of categories, so the category-specific results are more useful for a creator.

## Part C: Reaching a Goal Versus Raising Enough Money

The highest success rate does not necessarily identify the range that raises the most money. The overall median pledged is **$325** in the lowest range, compared with **$2,215** above $10,000 through $25,000. Therefore, lowering a target just to improve the chance of reaching it could leave a creator without enough funds.

The main-category table distinguishes median pledged across all campaigns in the selected range from median pledged among successful campaigns only. The latter describes past successes and should not be interpreted as the expected outcome for every creator. I emphasize medians because a small number of unusually large campaigns can pull the mean upward.

![Median pledged by main category and funding range](Graphs/final_median_pledged.png)

The labels show actual median dollars, while the colors use a logarithmic scale to make differences visible. These medians include both successful and failed campaigns; cells with fewer than 100 campaigns are blank.

I also examined the middle 50% of goals among successful campaigns:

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

These quartiles describe goals that were common among past successful campaigns. They are not guaranteed budgets or ranges proven to maximize success.

![Goal distributions by category and outcome](Graphs/final_goal_distributions.png)

The goal axis uses a logarithmic scale. Extreme points are hidden in the boxplots for readability but remain in the calculations. The boxes compare the middle 50% of goals for successful and failed campaigns.

## Part D: Subcategories and Sensitivity Checks

I repeated the analysis for all **165 main-category/subcategory pairs**, covering **158 distinct subcategory labels**. Keeping the main category separate prevents repeated labels from being combined. **98** pairs have at least one range containing 100 campaigns; **67** have no eligible range. The appendix reports every subcategory, including those with insufficient data under this rule.

I checked two choices that could affect the findings:

- **Outcome denominator:** Counting canceled and suspended campaigns as unsuccessful increases the sample to **255,024** ended USD campaigns. The overall rate falls from **41.76%** to **37.58%**. The highest-rate range changes in **0 of 15** main categories. Live and undefined campaigns remain excluded.
- **Minimum sample size:** Using 50 or 200 campaigns instead of 100 changes the selected range in **0 of 15** main categories. The notebook shows the comparisons for every category.

These checks help assess the pattern's stability, but they do not make the selected ranges uniquely optimal. Selecting the largest observed rate can overstate how well that range will perform in future data, and neighboring ranges may have similar rates.

## Conclusion

The data does not establish an ideal funding range for every Kickstarter category. Goals greater than $0 through $1,000 have the highest observed success rate in most main categories, while Dance peaks above $1,000 through $5,000. However, reaching a small goal does not mean a project can afford production.

I would advise creators to start with the minimum amount needed to deliver their project, then compare that amount with similar campaigns in their own subcategory. Success rates, pledged medians, and the successful-goal quartiles offer useful reference points. If a project needs much more than comparable campaigns usually raise, reducing the project scope or arranging additional funding may be more realistic than choosing an artificially low goal.

These are historical associations, not evidence that lowering a goal causes success. The dataset does not measure production costs, profit, delivery, or customer satisfaction. Marketing, project quality, audience size, campaign duration, and launch year could explain some differences between groups. The USD restriction and exclusion of malformed records also limit how broadly the findings apply. This descriptive analysis does not test whether differences between neighboring ranges are statistically significant, and it should not be treated as a forecast for today's Kickstarter market.

