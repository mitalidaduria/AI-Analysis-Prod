# Product Requirement Document (PRD): AI-Powered Payment Anomaly Detector

## 1. Problem & Opportunity
Our current rule-based transaction monitoring system flags suspicious transactions using rigid, static thresholds (e.g., transaction amount > ₹50,000 or > 3 transactions per hour). This approach results in a high **False Positive Rate (FPR) of 18%**, overwhelming our fraud operations team with manual reviews and causing transactional friction for legitimate users. 

By introducing a machine learning-driven anomaly detector, we can analyze behavioral patterns, velocity metrics, and historical user baselines in real time. This will allow us to catch complex, non-linear fraud patterns while reducing operational fatigue.

## 2. Target Users
*   **Risk & Fraud Operations Team:** Internal investigators who review flagged anomalies. They need clear, interpretable model features explaining *why* a transaction was flagged.
*   **End Customers (Indirect):** Legitimate users who will experience fewer false blocks or artificial payment delays.

## 3. Solution Overview
An asynchronous AI scoring pipeline that evaluates payment transactions immediately after the initial core gateway validation. The system assigns a risk score between `0.0` and `1.0`. 
*   **Score < 0.7:** Auto-approve.
*   **Score 0.7 - 0.89:** Step-up authentication (Trigger 2FA / OTP challenge).
*   **Score ≥ 0.90:** Route to the Risk Operations queue for manual review within 15 minutes.

---

## 4. Data Requirements

### 4.1 Feature Engineering & Input Data Sources
The model will ingest data from three primary architectural tables:

| Source Data Category | Specific Features Ingested | Data Type | Latency/Availability |
| :--- | :--- | :--- | :--- |
| **Transaction Core** | Amount, Currency, Payment Method (UPI, Card, NetBanking), Merchant Category Code (MCC) | Structured | Real-time payload |
| **User Baseline** | Historical median transaction value (30-day window), standard deviation of amounts | Aggregated | Cache layer (< 10ms) |
| **Velocity Metrics** | Count of transactions in the last 15 mins, 1 hour, and 24 hours | Calculated | Rolling stream window |

### 4.2 Data Quality & Validation Gates
Before a transaction payload is passed to the inference engine, it must pass the following data contracts:
*   `amount` must be a positive float (`> 0`).
*   Null values in critical fields (`user_id`, `merchant_id`) must trigger a fallback to the legacy rule-based engine rather than crashing the pipeline.

---

## 5. Model Requirements & Acceptance Criteria

Based on the machine learning validation frameworks established in our technical system design sessions, the model must satisfy the following matrix before production deployment:

### 5.1 ML Evaluation Metrics
*   **Primary Metric:** Recall $\ge 92\%$. We cannot afford to miss actual fraudulent patterns.
*   **Secondary Metric:** Precision $\ge 85\%$ (equivalent to maintaining an acceptable False Positive Rate).

### 5.2 Technical Acceptance Matrix
$$\begin{array}{|c|c|c|}
\hline
\textbf{Metric} & \textbf{Minimum Baseline (Hard Constraint)} & \textbf{Target Goal} \\ \hline
\text{Precision} & 80\% & 85\% \\ \hline
\text{Recall} & 90\% & 92\% \\ \hline
\text{F1-Score} & 0.84 & 0.88 \\ \hline
\text{Inference Latency} & \le 120\text{ ms} & \le 80\text{ ms} \\ \hline
\end{array}$$

### 5.3 Model Explainability (SHAP/LIME)
For every transaction flagged with a risk score $\ge 0.7$, the model must output the top 3 contributing feature drivers (e.g., `velocity_15m: +0.42`, `amount_deviation: +0.28`). These must be populated in the Fraud Operations Dashboard to provide immediate context to investigators.

---

## 6. Non-Functional Requirements
*   **Throughput:** The inference engine must handle a peak throughput of **1,200 Transactions Per Second (TPS)**.
*   **High Availability:** 99.99% uptime. If the model service goes down, the system must seamlessly fall back to the legacy static rules engine within 200 milliseconds to avoid blocking the payment pipeline.

## 7. Monitoring & Model Degradation Plan
*   **Data Drift:** A daily scheduled pipeline will calculate the Population Stability Index (PSI) on incoming transaction distributions against the baseline training set. A **PSI > 0.2** will automatically trigger a Slack/PagerDuty alert for target data drift.
*   **Concept Drift:** Performance degradation will be monitored via weekly reconciliation loops using marked fraud labels from operations. If Recall drops below **88%** in a rolling 7-day window, a retraining pipeline is auto-triggered.

## 8. Rollback Plan
If the model exhibits erratic behavior in production (e.g., False Positive Rate spikes $> 30\%$, causing system blocks), the System Administrator can toggle a feature flag via the configuration console to divert traffic away from the AI engine back to the legacy rule engine instantly without a code redeployment.

---

## 9. What This Spec Explicitly Does NOT Cover
To ensure absolute clarity on project scope, the following capabilities are out of scope for this phase:
*   **Real-Time Card Authorization Blocking:** This system does not sit inline to block transactions mid-flight at the network/issuer switch level. It scores transactions asynchronously immediately post-authorization.
*   **Consumer-Facing UX Challenges:** Designing the mobile application UI screens for step-up authentication or verification alerts is handled by the core consumer product team.
*   **International Cross-Border Anomalies:** This iteration is optimized strictly for domestic payment patterns (UPI and local card instruments) and explicitly excludes multi-currency international remittance patterns.

---

## 10. Success Criteria
*   **Operational Efficiency:** Reduce the daily volume of manual review cases handled by the Risk Operations team by **35%** within 60 days of launch.
*   **Fraud Reduction:** Maintain or decrease the current financial loss rate due to undetected fraud patterns over a quarterly evaluation period.
