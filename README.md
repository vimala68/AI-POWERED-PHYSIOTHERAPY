# AI-POWERED-PHYSIOTHERAPY
# PhysioAI – AI-Powered Physiotherapy System

A Streamlit dashboard for exploring exercise labels and movement measurement data.

## Files
- `app.py` – complete Streamlit dashboard
- `requirements.txt` – Python dependencies

## Expected dataset
Upload your cleaned merged CSV file in the sidebar. The CSV must contain a column named `pose`.
The dashboard is compatible with the merged dataset structure that includes `pose`, `pose_id`, and numeric movement measurement columns.

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Run in Google Colab
1. Upload this ZIP file to Colab.
2. Extract it:
```python
!unzip -o PhysioAI_Full_Streamlit_Project.zip -d /content/physioai
```
3. Install dependencies:
```python
!pip install -q -r /content/physioai/requirements.txt
```
4. Start Streamlit:
```python
%cd /content/physioai
!streamlit run app.py --server.port 8501 --server.address 0.0.0.0 > /content/streamlit.log 2>&1 &
```
5. Create a public tunnel using your own ngrok account and authentication token:
```python
from pyngrok import ngrok
from getpass import getpass

ngrok.set_auth_token(getpass("Enter your ngrok auth token: "))
public_url = ngrok.connect(8501)
print(public_url)
```
6. Open the printed URL. Upload `Physiotherapy_Final_Cleaned.csv` in the dashboard sidebar if it is not already in the app folder.

## Features
- Single-exercise dropdown selection
- Dynamic filtered record counts and KPI cards
- Exercise distribution bar and donut charts
- Numeric measurement histogram and summary statistics
- Two-measurement scatter plot
- Searchable dataset preview
- Download filtered exercise data

Note: This is a dataset analytics prototype, not a clinical diagnostic or treatment tool.
