# RWJBarnabas Health — Patient Experience Scorecard

Analysis of patient-experience star ratings across RWJBarnabas Health's
12 acute-care hospitals in New Jersey, using public CMS Hospital Compare data.

## Question

How do RWJBarnabas Health's NJ hospitals compare on patient experience?

## Method

- Loaded CMS Hospital General Information (~5,000 US hospitals).
- Filtered to New Jersey, then to RWJBH acute-care facilities via
  entity matching on facility name (refined iteratively to remove
  false matches and a non-acute-care facility).
- Joined to HCAHPS patient-survey summary star ratings on Facility ID.
- Ranked and visualized the results.

## Finding

Ratings range 2–4 stars. Monmouth Medical Center leads at 4; most
facilities sit at the national-median 3; three lag at 2.

![Scorecard](rwjbh_scorecard.png)

## Data

Data is not committed (large public dataset). Download from the
CMS Provider Data Catalog: https://data.cms.gov/provider-data/topics/hospitals
Extract into a `cms-data/` folder, then run the notebook.

## Tools

Python, pandas, matplotlib, Jupyter.

## Limitations

Public Medicare HCAHPS data only; a point-in-time snapshot, not
RWJBH internal metrics.
