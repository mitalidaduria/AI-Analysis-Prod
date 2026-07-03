**Product Context:** A machine learning model designed to detect and flag fraudulent payment transactions in real-time.
**North-Star Metric:** Paymetn Success Rate (non-fraud)
Formula: (Success Non Fraud Transactions/Total Non Fraud Transactions) * 100
Target: >= 98.5%
**Guardrail Metrics:** False Positive Rate
Threshold: <= 0.1% (Crucial to ensure we arent blocking legitimate customers).
**Customer Metrics:** Avg Transaction Latency
Why: We must ensure the fraud detection model doesnt slow down the checkout process, which would hurt the user experience.
**Data Collection Plan:** Logs exported from the paymetn gateway to a BigQuery table; dashboarding via Tableau.
**Review Cadence:** Bi-weekly model performance review wih the Data and Prod leads.
