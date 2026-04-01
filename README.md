# AI Manufacturing Intelligence Pipeline

**MG IT Solutions — Serverless AWS POC**

End-to-end serverless AI pipeline for UK manufacturers. Ingests production line sensor data and quality inspection results, applies AI-driven quality control analysis, yield prediction, and OEE optimisation.

## Target Prospects
- Automotive manufacturing (Church's, Cosworth, Mahle, Mann+Hummel, Piper Exhaust)
- Food manufacturing (Weetabix, Whitworth Bros, Heygates, Princes)
- Chemical/materials manufacturing (Hexcel, Scott Bader, Innovia)
- Industrial/engineering (AE Sherwell, Silverstone Technology Cluster)

## Lambda Functions (7 total, ARM64)
| Function | Memory | Purpose |
|----------|--------|---------|
| ingest-production-data | 2GB | Sensor readings, quality inspections, MES exports |
| quality-analysis | 16GB | SPC (X-bar/R, Cp/Cpk, Western Electric rules), defect detection |
| yield-prediction | 16GB | Bedrock Claude batch yield forecasts with confidence intervals |
| oee-optimisation | 8GB | OEE = Availability × Performance × Quality |
| root-cause-analysis | 16GB | 5-Why analysis trees, CAPA recommendations |
| generate-reports | 4GB | Shift reports, weekly quality summaries, executive dashboards |
| dashboard-api | 1GB | REST API: /quality, /yield, /oee, /alerts, /reports |

## Industry Standards Supported
- ISO 9001:2015, IATF 16949, BRC Global Standards, ISO 22000, GMP

## Cost
**~£92-195/month** vs £275k-620k/year traditional Year 1

## Deployment
```bash
sam build
sam deploy --guided --region eu-west-2
```

---
*Built by MG IT Solutions — AI & Cloud Services, Northampton, UK*
