# Netflix Ads Campaign Analysis III | Budget allocation

**Should TikTok receive more of the budget?** I would test a 60% TikTok allocation while keeping 40% on Instagram. TikTok earned more attributed revenue on less spend in 2025, but its highest-spend month also had its lowest return.

This Google Sheets dashboard uses Workintech training data. The figures describe a case study and do not represent Netflix’s actual results.

## Annual performance

| 2025 metric | Instagram | TikTok |
|---|---:|---:|
| Share of spend | 55% | 45% |
| Ad spend | $624,905 | $510,905 |
| Attributed revenue | $1,213,255 | $1,522,890 |
| Annual ROAS | 1.94× | 2.98× |
| Contribution after ads at a 40% margin | −$139,603 | +$98,251 |

Annual ROAS divides total attributed revenue by total ad spend. The **40% pre-ad contribution margin is a scenario assumption**. At that margin, each dollar of sales contributes $0.40 toward advertising and fixed costs. Break-even ROAS is 1 / 0.40 = **2.50×**. The last row subtracts ad spend from 40% of revenue and excludes fixed costs.

## Reading the dashboard

[Download the Excel workbook](./Netflix-Ads-2025-III.xlsx) and open **Graphs** for four charts and **SUMMARY** for the channel recommendations. The updated strategy and margin scenario begin at row 40.

- **Instagram clicks and impressions.** Monthly totals make the trend easier to see than 365 daily bars. From May to July, impressions fell from 1.83 million to 1.63 million while click-through rate rose from 1.99% to 2.17%.
- **Annual spend by channel.** Instagram received $114,000 more than TikTok. TikTok generated $309,635 more attributed revenue.
- **Monthly spend and ROAS by channel.** Read spending on the left axis and ROAS on the right. TikTok peaked at 3.22× in October and fell to 2.34× in December. Instagram peaked near 2.07× in October and November, below the assumed break-even point.

## Budget experiment

Keep total spend fixed. Compare the current 55/45 Instagram–TikTok mix with 40/60 across matched markets over the same dates. Track incremental contribution after ad spend and monitor Instagram reach. Consider 35/65 only if contribution improves and reach stays within the agreed range.

Separately, test a modest reduction in December TikTok spending. Compare the revenue lost with the cost saved. A higher average ROAS alone would not justify the cut if total contribution falls.

## Project series

[Part I · Instagram performance](https://github.com/rersoy76-source/Netflix-Ads-Performance-Analysis-I-NYU) · [Part II · Channel comparison](https://github.com/rersoy76-source/Netflix-Ads-Campaign-Analysis-II-NYU)

Rıza Ersoy · NYU Stern MSBAi preparation portfolio

