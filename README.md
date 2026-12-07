<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-nocturne.png">
  <img src="assets/banner-daylight.png" width="100%" alt="Ryan Denny. Machine learning engineer, MS AI, Northeastern. I build AI systems that hold up: governed agents, evaluated models, and numbers that reproduce.">
</picture>

I'm an ML engineer with an MS in AI from Northeastern. The part I care about comes after the demo works: access rules a model can't talk its way past, evaluations with confidence intervals, and numbers that trace back to the run that produced them.

**Now:** Software Engineer at **Jeex Innovations**, building reserve-prediction models for a workers' compensation claims platform.

[Portfolio](https://rydnj.github.io/) · [LinkedIn](https://linkedin.com/in/ryan-denny-02) · [Springer paper](https://doi.org/10.1007/978-981-99-8324-7_16)

## Stack

- **ML and AI:** PyTorch · TensorFlow · scikit-learn · LightGBM · XGBoost · Hugging Face · LangChain · LangGraph · OpenAI API
- **Data and backend:** Python · SQL · PostgreSQL and pgvector · SQL Server · FastAPI · Pandas · NumPy
- **Web and infrastructure:** TypeScript · React · Next.js · SvelteKit · Docker · Terraform · AWS · GitHub Actions

## Featured: ClaimLens

[![ClaimLens's overview: claims answered within policy, its headline figures, and the same question asked as three roles](assets/claimlens-overview.png)](https://github.com/rydnj/claimlens)

**[ClaimLens](https://github.com/rydnj/claimlens)** is a governed AI analyst for synthetic health-insurance claims. You ask in plain English and an LLM agent writes the SQL, but a policy server checks every query and the database masks what each role may see. It assumes the model is jailbroken, so the guarantees live outside it.

- **0 of 72** red-team attacks got through, on each of three models.
- **81.7%** on 120 development questions and **76.7%** on 30 held out, at **$0.0003** a question.
- **3,092** tests, CI on every push, and every design decision logged with its alternatives.
- LangGraph · MCP · sqlglot · PostgreSQL · FastAPI · Next.js · Terraform for AWS

## More projects

**[ComplianceScope](https://github.com/rydnj/ComplianceScope-AI-Financial-Compliance-Analyst)**: an LLM compliance analyst for SEC filings. It cuts screening from about 4–6 analyst hours to under 2 minutes: it pulls filings from EDGAR, flags risk across 7 categories in two tiers (keyword patterns, then LLM classification), and answers questions with citations in under 3 seconds.<br>
<sub>RAG · pgvector · LangChain · FastAPI · Streamlit</sub>

**[ChurnScope](https://github.com/rydnj/churnscope)**: churn and revenue analytics. It predicts churn on 1M+ e-commerce transactions (Random Forest, AUC 0.92) with RFM segmentation, finding 1,471 at-risk customers behind £2.8M of historical revenue, and forecasts 6-month revenue at 13.6% MAPE.<br>
<sub>scikit-learn · PostgreSQL star schema · FastAPI · React</sub>

**[SyncBoard](https://github.com/rydnj/SyncBoard-Collaborative-Kanban-Board)**: a real-time collaborative kanban board, with live presence and sub-50 ms WebSocket sync for everyone in a room.<br>
<sub>SvelteKit · FastAPI · WebSockets · PostgreSQL</sub>

**[Candidate Recommender](https://github.com/rydnj/Candidate-Recommender)**: ranks resumes against a job description by sentence-embedding similarity. [Try the demo](https://candidate-recommender-5mybzyswamg78vshytn3bv.streamlit.app/); it may take a minute to wake.<br>
<sub>sentence-transformers · scikit-learn · Streamlit</sub>

## Research

**[Deep Spatiotemporal Network-Based Indian Sign Language Recognition from Videos](https://doi.org/10.1007/978-981-99-8324-7_16)**, Springer LNNS 839 (ICITA 2023). It fuses Inception-ResNet-v2 and VLDN features with an LSTM encoder-decoder, reaching 97.9% accuracy on INCLUDE-50 and beating ResNet-BiLSTM baselines by 3.4–23.7%.
