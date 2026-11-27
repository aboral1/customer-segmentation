# Customer Segmentation Streamlit Dashboard

An interactive Streamlit dashboard for segmenting retail customers using RFM analysis and K-Means clustering. The dashboard explores customer recency, purchase frequency, monetary value, cluster profiles, and model quality.

## Quick Start

From the project directory, create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install streamlit pandas numpy plotly scikit-learn openpyxl
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Start the dashboard:

```bash
streamlit run Customer_Segmentation_streamlit.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

## Dashboard Features

- **Interactive controls:** Select 2 to 10 clusters; the dashboard recomputes the model and visualizations when the selection changes.
- **3D visualization:** Explore customers in RFM space, inspect customer details on hover, and view the scaled cluster centroids.
- **Cluster analysis:** Compare cluster-level RFM averages and medians, customer counts and shares, and revenue totals and shares.
- **Distribution charts:** View box plots for Recency, Frequency, or Monetary values and 2D scatter plots for each pair of RFM metrics.
- **Data table:** Filter customers by cluster, sort by an RFM metric, and download the filtered results as CSV.
- **Model evaluation:** Optionally compare WSS and silhouette scores for cluster counts from 2 through 10, with a recommendation based on the highest silhouette score.
- **Overview metrics:** Review total customers, transactions, and revenue, along with the selected model's cluster count, WSS, silhouette score, and average cluster size.

## RFM Methodology

The application converts transaction data into customer-level RFM features:

| Metric | Definition |
| --- | --- |
| Recency | Days since the customer's latest purchase, relative to one day after the latest date in the dataset |
| Frequency | Number of unique invoices placed by the customer |
| Monetary | Total value of the customer's completed transactions |

Before RFM calculation, the application:

- Removes rows with missing customer IDs
- Removes cancelled invoices whose invoice number starts with `C`
- Removes transactions with zero or negative quantity or unit price
- Adds a `TotalAmount` value equal to quantity multiplied by unit price

RFM values are standardized with `StandardScaler` before training K-Means. The default cluster count is 4, and the model uses a fixed random state of 42.

## Dataset

Place the retail dataset at:

```text
data/Online Retail.xlsx
```

The app expects the following source columns:

- `CustomerID`
- `InvoiceNo`
- `InvoiceDate`
- `Quantity`
- `UnitPrice`

The bundled dataset is the UCI Online Retail dataset. Other compatible datasets must use the same column names and data types.

## Technology Stack

- Python
- Streamlit
- pandas
- NumPy
- Plotly
- scikit-learn
- openpyxl

## Using the Dashboard

1. Choose a cluster count in the sidebar. The default is 4.
2. Review the overview metrics and use **Show Elbow & Silhouette Analysis** to compare candidate cluster counts.
3. Explore the 3D view and hover over points for customer-level RFM details.
4. Compare cluster profiles and customer/revenue shares in **Cluster Analysis**.
5. In **Distribution Charts**, choose an RFM metric and inspect its box plot or the 2D RFM projections.
6. In **Data Table**, select clusters, choose a sort metric, and download the filtered customer data.

## Tips for Interpreting Segments

- Lower Recency means a more recent purchase.
- Higher Frequency means more distinct invoices.
- Higher Monetary means higher total transaction value.
- Use the cluster profiles and visualizations together to understand each group. K-Means cluster numbers are arbitrary identifiers; the dashboard does not automatically assign business labels such as "Loyal" or "At Risk."
- Treat the silhouette score and elbow plot as decision aids, not definitive answers. Consider whether the resulting segments are useful for your business context.

## Troubleshooting

- If the app cannot load its data, confirm that `data/Online Retail.xlsx` exists relative to the project directory and contains the required columns listed above.
- If a Python package is missing, activate your virtual environment and install the dependencies from the Quick Start section.

## Project Structure

```text
.
├── Customer_Segmentation_streamlit.py
├── Customer Segmentation.ipynb
├── README.md
├── customer_segments.csv
└── data/
    └── Online Retail.xlsx
```

## Model Evaluation

- **WSS / inertia:** Sum of squared distances within clusters. Lower values generally indicate tighter clusters.
- **Silhouette score:** Measures how similar customers are to their own cluster compared with neighboring clusters. Scores range from -1 to 1, with higher values generally better.
- **Elbow method:** Helps identify a cluster count after which additional clusters provide diminishing reductions in WSS.

These metrics are best used together rather than as the sole basis for selecting a segment count.
