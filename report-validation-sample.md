# Check a KPI against the source

*Adapted from Part II, Chapter 3 and Part V of the [Power BI Bible](Power-BI-Bible-V3.pdf). This example uses the Microsoft Financial Sample.*

A card can show a plausible number even when it uses the wrong measure or ignores a filter. Start with a result you can calculate independently and make sure the source and report use the same rows.

## Reconcile the grand total and a filtered subset

1. Clear the test selections and check the visual, page, and report filters. Record Total Sales, Total Profit, and Profit Margin % from the report, along with any filters you keep.
2. Apply the same filters to the cleaned source. Sum Sales and Profit separately, then divide total Profit by total Sales. If total Sales is zero or blank, expect the margin measure to return blank.
3. Compare the source totals and margin with the report. A margin of 0.125 should display as 12.5% when formatted to one decimal place.
4. Select one product and one country. Apply the same selections in the source and repeat the calculation. A grand total can match even when a dimension fails to filter the underlying rows.

## Trace a mismatch

| Symptom | What to check first |
|---|---|
| Every country shows the same sales | Check whether the slicer filters the visual. Then check the active Country relationship, matching keys, and any DAX that clears country filters. |
| The margin total looks wrong | Recalculate total profit divided by total sales. An average of the displayed row percentages gives each row equal weight and can produce a different result. |
| The chart looks plausible but answers a different question | Inspect the fields and aggregations. In my retail capstone, a monthly line chart summed the order-year field. I replaced it with Total Sales. To verify the result, compare one plotted month with the source total under the same dates and filters. |

Record the filters, source totals, and report values so another person can repeat the check.
