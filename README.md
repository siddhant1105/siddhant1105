### Hi, I'm Siddhant 👋

**Data Engineer** building AWS lakehouses and the agentic systems that operate them.

Currently building an end-to-end insurance data platform in public: batch lakehouse, ML serving, multi-agent triage, and AIOps on top.

#### Featured work

| Project | What it is | Stack |
|---|---|---|
| [insurelake](https://github.com/siddhant1105/insurelake) | Serverless life-insurance lakehouse: medallion architecture, DQ gates, orchestration | Glue, PySpark, Step Functions, Athena, Terraform |
| [claims-triage-agents](https://github.com/siddhant1105/claims-triage-agents) | Multi-agent claims triage with deterministic risk rules | Bedrock AgentCore, Strands SDK, Claude |
| [pipeline-sentinel](https://github.com/siddhant1105/pipeline-sentinel) | AIOps agent that diagnoses failed pipeline runs into structured incident reports | AgentCore, Strands, CloudWatch, SNS |
| [loan-approval-service](https://github.com/siddhant1105/loan-approval-service) | Production ML service with a training quality gate | scikit-learn, FastAPI, Docker |

#### How these fit together

```
InsureLake (data platform) ──> loan-approval-service (ML on the data)
        │
        ├──> claims-triage-agents (agents query the gold layer)
        └──> pipeline-sentinel (agents operate the platform itself)
```

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

📫 Reach me: [LinkedIn](https://www.linkedin.com/in/siddhantpillai/)
