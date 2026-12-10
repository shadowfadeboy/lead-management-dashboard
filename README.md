![Leads Management Dashboard](lead-management-dashboard.png)
# Leads Management Dashboard (Power BI)

An interactive Power BI dashboard that tracks lead generation and sales performance: where leads come from, what status they are in, how they trend over time, and how quickly the team follows up.

![Leads Management Dashboard](images/dashboard.png)

> **Data note:** Company data is not included in this repository. [Choose one and delete the other: "Figures shown are from an anonymised sample." / "This version uses the public X Education Leads dataset."]

---

## Business Problem

The sales team needed one place to see:
- How many leads are coming in, and from which sources
- Which leads are contacted and which are not
- How lead value is distributed across statuses and cities
- Where follow-up delays slow down conversion

## Dashboard Features

**KPI cards**
- Total Leads
- Total Lead Value
- Average Lead Value
- Contacted Leads
- Not Contacted Leads

**Visuals**
- Lead by Status
- Lead by Source
- Monthly Trends by Lead
- Lead Value by Status
- Lead by Cities (map)
- Public vs Non-Public leads

**Filters (slicers)**
- Date Range, Status, Source, City, Assigned To

## Key Insights

Write 3 to 4 findings in general terms, for example:
- [Which lead source brought the most leads, as a percentage]
- [Which status holds the largest share of leads]
- [Which months had the highest lead volume]
- [What share of leads had no contact, and what it suggests]

## Technical Approach

1. **Data preparation:** Cleaned and shaped the data using Power Query, Excel and Python (Pandas)
2. **Data modeling:** Built relationships between lead, status, source and city data
3. **DAX measures:** Created measures for total leads, lead value, contacted vs not contacted leads, and contact delay
4. **Dashboard design:** Built interactive visuals with slicers so stakeholders can filter by date, source, status and city

### Sample DAX

Replace this with your own real measure:

```DAX
Total Leads = COUNTROWS(Leads)

Contact Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(Leads), Leads[Contacted] = TRUE()),
    COUNTROWS(Leads)
)
```

## Recommendations

- [Example: prioritise follow-up on leads with no contact]
- [Example: invest more in the best-performing source]

## Tools Used

Power BI · DAX · Power Query · Excel · Python (Pandas)


## About Me

**Gowtham G** · Data Analyst
[LinkedIn](https://www.linkedin.com/in/your-linkedin-handle) · [GitHub](https://github.com/gowtham-g-insights)
