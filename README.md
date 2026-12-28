# Cayman Airways Route Optimization

For our University of Cincinnati Decision Models project, we looked at which international routes Cayman Airways should fly in a typical peak-season week and how many round trips it should schedule. We compared the baseline schedule with two alternatives: optimizing the existing routes and allowing up to two new destinations.

## Recommendation

Add **four weekly round trips to Atlanta** and **three to Houston**, suspend service to Denver and Los Angeles, and adjust frequencies on several existing routes. Under our assumptions, the expansion plan used **242.35 of 248 available fleet hours** and increased modeled weekly operating profit by about **$62,900** compared with optimizing the existing routes alone.

| Scenario | Modeled weekly operating profit |
| --- | ---: |
| Baseline schedule | $606,549 |
| Optimized existing routes | $969,320 |
| Optimized network with expansion | $1,032,191 |

Dallas was a close alternative. The Atlanta–Dallas combination earned about **$3,275 less per week** in the model than Atlanta–Houston.

## How we built the model

We used 2025 BTS T-100 Segment data to summarize Cayman Airways flights to and from Grand Cayman by route, month, and direction. The Excel workbook contains the baseline schedule and our assumptions for fares, demand, operating costs, and fleet capacity.

In Python, we used OR-Tools and the CBC solver to decide which routes to operate and how many weekly round trips to assign to each. The model accounts for available aircraft hours, passenger demand, and minimum service requirements. We checked the Python results against the Excel benchmark and tested how the recommendation changed when we adjusted operating costs, demand, and fleet capacity.

The results represent one peak-season week. Before putting the recommendation into practice, the airline would need to validate the estimates and check flight timing, staffing, and aircraft assignments.

## Project files

| File | What’s inside |
| --- | --- |
| [Cayman_Airways_Route_Optimization.ipynb](Cayman_Airways_Route_Optimization.ipynb) | Python model, scenario comparisons, and sensitivity analysis |
| [Cayman_Airways_Data.xlsx](Cayman_Airways_Data.xlsx) | Baseline schedule, model inputs, Excel benchmark, and data definitions |
| [2025_GCM_data.csv](2025_GCM_data.csv) | BTS flight data used in the notebook |
| [Route_Optimization_Written_Report.pdf](Route_Optimization_Written_Report.pdf) | Written analysis, charts, and recommendation |

## Run the notebook

1. Put the notebook, `2025_GCM_data.csv`, and `Cayman_Airways_Data.xlsx` in the same folder. Keep those exact input filenames.
2. Install the required packages:

   ```bash
   python -m pip install jupyter pandas openpyxl ortools matplotlib
   ```

3. Open `Cayman_Airways_Route_Optimization.ipynb` in Jupyter. Restart the kernel and run all cells.

## Team and my contribution

**Team:** Anna Lewis, Finn Kephart, Atherva Patil, and Daniel Robert

I helped build the Python notebook and Excel workbook. Our team reviewed the model assumptions and checked the results together.

**AI Assistance:** We used ChatGPT to help with research, model development, Python coding, and troubleshooting.
