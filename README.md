# Procurement_Agent
## 📌 Project Overview
This project simulates an **Agentic AI-based workflow** for automating the B2B RFP (Request for Proposal) response process.  
The solution uses **AutoGen** and **Gorq** to orchestrate multiple specialized AI agents:

- **Master Agent**: Orchestrates the end-to-end flow of RFP response.
- **Sales Agent**: Scans URLs, identifies RFPs, and extracts submission deadlines.
- **Technical Agent**: Maps RFP product requirements to OEM SKUs using spec matching.
- **Pricing Agent**: Consolidates product + test costs into final pricing.

The goal is to **improve timely RFP responses** by automating SKU matching and pricing preparation.

---

## ⚙️ Agent Workflow

### Master Agent
- Orchestrates all steps
- Prepares RFP summary
- Sends contextual details to Technical & Pricing Agents
- Consolidates final RFP response

### Sales Agent
- Scans predefined URLs for RFPs due in the next 3 months
- Summarizes RFP requirements & deadlines
- Sends selected RFP to Master Agent

### Technical Agent
- Receives product requirements
- Matches RFP specs with OEM datasheets
- Computes **Spec Match %**
- Prepares comparison table for top 3 OEM recommendations
- Selects final OEM SKU and shares with Master & Pricing Agents

### Pricing Agent
- Receives test & acceptance requirements
- Uses synthetic pricing tables for products and services
- Consolidates total costs
- Sends pricing table to Master Agent
