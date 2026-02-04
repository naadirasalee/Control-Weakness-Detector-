# Control Weakness Detector using Python

This project is a simple Python based tool that helps identify potential control weaknesses in audit or risk related text.

The idea is to simulate how analytics can support auditors and risk professionals by quickly scanning narratives (for example audit findings or management responses) and highlighting areas that may indicate control gaps.

## What this project does
- Takes a block of text as input (e.g. an audit finding or control description)
- Looks for common control risk indicators using rule-based logic
- Classifies potential weaknesses (such as access control issues, lack of monitoring, or missing approvals)
- Produces simple visual outputs to support analysis

## Why I built this
I created this project to explore how data analytics and basic automation can be applied in an IT audit and risk management context.  
It demonstrates how structured logic and visuals can help auditors prioritise areas of concern more efficiently.

## Tools used
- Python
- Pandas
- Matplotlib / Seaborn (for visuals)

## Files in this repository
- `control_weakness_detector.ipynb` – main analysis notebook

## How to use
1. Open the notebook
2. Paste or edit the sample control text in the designated cell
3. Run the notebook to view detected risk indicators and visual summaries

## Use case
This project is relevant for:
- IT Risk Analysis
- Technology Risk
- Internal Audit
- Governance, Risk, and Compliance (GRC)
- Data analytics applications in audit environments
