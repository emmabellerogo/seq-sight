# Seq-Sight

**Hourly temperature forecasting that compares an LSTM against a hand-written self-attention model, with attention heatmaps, deployed across three clouds.**

[**Live app**](https://cst-435-topic-4-seq-sight-pb5jwfwvdotwudcv9fuifb.streamlit.app/) · [API](https://seq-sight-api.onrender.com) · [Model card](MODEL_CARD.md) · [Video walkthrough](https://www.loom.com/share/2c4aebe3ddad42808a0758bc4bda2c57)

| | |
|---|---|
| **Task** | Forecast the next 24 hours of temperature from the previous 72 hours, on the Jena Climate dataset |
| **Models** | A PyTorch LSTM baseline and a model with a scaled-dot-product self-attention block I wrote by hand (no `nn.MultiheadAttention`), checked against a NumPy reference |
| **Result** | Mean test error over 3 seeds each: LSTM 1.869 °C, attention 1.945 °C. A persistence baseline (repeat the last temperature) scores 3.415 °C, so both models learned real structure |
| **Finding** | The attention model did **not** beat the LSTM. Every LSTM seed was better than every attention seed on validation. This is for untuned settings, one weather station and one training budget, matched in steps rather than compute, so it says nothing general about attention |
| **Explanations** | Heatmaps of the attention weights show which past hours the encoder attended to. They are input-to-input weights, not a causal explanation of a forecast |
| **Rigor** | Chronological train, validation and test splits; preprocessing fitted on training data only; 6 runs of 50 epochs (52,650 steps each) with matched seeds |
| **Stack** | Streamlit → FastAPI on Render → Supabase Postgres, with only an input hash stored for each forecast |
| **Author** | Emma Rogoveanu (individual project, built from a course starter template, with documented AI assistance) |

Built for CST-435 at Grand Canyon University. Status: implemented and deployed, with CI passing.

> **Live demo status:** the Supabase database is paused to stay within the free plan, so forecasts and history won't load until it is restored. The results below are from the working deployment.

## Model comparison

Final test MAE in °C, from the SQL in [docs/model-comparison.sql](docs/model-comparison.sql). Emma ran the query in the Supabase SQL editor; the outputs are stored in [docs/results/](docs/results/README.md). Each model has 3 runs (seeds 0, 1, 2; LSTM run ids 1 to 3, attention run ids 4 to 6), all trained for the same 50 epochs / 52,650 optimizer steps. Data version `jena-mpi-roof-h1-60138aac7d898b8c`.

| Model | Runs | Mean test MAE (°C) | SD across seeds (°C) | Mean validation MAE (°C) | SD across seeds (°C) |
|-------|-----:|-------------------:|---------------------:|-------------------------:|---------------------:|
| LSTM baseline | 3 | 1.8689 | 0.0070 | 1.8387 | 0.0045 |
| Self-attention | 3 | 1.9452 | 0.0122 | 1.9070 | 0.0154 |

The SD is the sample standard deviation (n − 1) of the per-run MAE **across the three training seeds**. It measures how much the trained models vary with the seed. It is not prediction uncertainty, not a confidence interval, and says nothing about how sure a model is about a forecast; with three seeds it is itself imprecise. A persistence baseline (repeat the last temperature) has test MAE 3.4150 °C (local evaluation file, not part of the SQL).

On this test split the LSTM's mean MAE is 0.0763 °C lower than attention's (1.9452 − 1.8689), and every LSTM seed was below every attention seed on validation. Both models are far better than persistence. This is a result for these untuned settings, one station and one training budget; it does not show that attention is a worse architecture in general, and the budget was matched in steps, not in compute. Professor Artzi approved the existing training approach (per Emma; no written record is in the repository).

## Contributor and individual deliverables

This project was completed by one person, Emma Rogoveanu, working alone over about a week. There is no partner, team or division of work to describe.

| Contributor | Video (3–5 min) | Engineering report (750–1000 words) | Contribution evidence |
|-------------|-----------------|--------------------------------------|-----------------------|
| Emma Rogoveanu | [Emma Rogoveanu — Product Demonstration](https://www.loom.com/share/2c4aebe3ddad42808a0758bc4bda2c57) (access and duration not yet verified) | [docs/engineering-report.md](docs/engineering-report.md) (AI-assisted; **final review by Emma pending**) | This README and the AI-assistance log; commit history; [docs/results/](docs/results/README.md) |

The engineering report and the video script were AI-assisted. Emma supplied her personal reflection and recorded and presented the video herself. Detailed assistance records are in [`ai-documentation/`](ai-documentation/).

### Contribution summary

- Emma Rogoveanu completed Seq Sight individually, using Professor Artzi's Attend-It starter and documented AI assistance. There is no partner or division of work.
- Scope: she chose Variant A (Jena Climate, 72 h input, 24 h forecast) and the customer story.
- Starter: the Attend-It template supplied the three-cloud structure and scaffolding; the Seq Sight data, models, API, UI and documentation replaced its classification parts.
- Data: she applied schema `002`, uploaded the corpus to Supabase, and checked access and split counts.
- Models: an LSTM baseline and a hand-written scaled-dot-product attention model, six 50-epoch runs (three seeds each); Professor Artzi approved the training approach (per Emma).
- Deployment and results: she ran the comparison SQL, registered the runs, deployed Streamlit, Render and Supabase, and checked the deployed flow. She ran the live integration test from her terminal (2 passed, 2026-10-28) and CI is green.
- AI assistance: used for code, tests, workflows, documentation, the engineering report and the video script (records under `ai-documentation/`). The report includes Emma's personal reflection; she recorded and presented the video.
- Still to do by Emma: final review of the report, model card and dataset card; check that the video link opens for viewers who are not signed in and that its duration is 3–5 minutes; confirm the "confidently wrong" wording with the instructor.

## Project tasks: who did what

Detailed assistance records are in the logs under [`ai-documentation/`](ai-documentation/); this table is a summary.

| Task | Professor-provided starter | Emma | AI assistance |
|---|---|---|---|
| Three-cloud structure, starter schema `001_init.sql`, Attend-It code | Provided | Assignment owner; adapted the starter | Helped adapt |
| Variant, dataset, 24 h horizon, scope | | Chose Variant A (Jena Climate) | Helped review requirements |
| Corpus preparation, schema `002`, upload | | Applied schema, uploaded corpus, checked access and split counts | Drafted loader, preprocessing code, schema, docs |
| Models, training workflow, six 50-epoch runs | | Ran training; Professor Artzi approved the approach (per Emma) | Drafted model and training code and training review |
| Registration, API, Streamlit UI, deployment | Template scaffolding | Registered runs, configured and checked the deployment | Drafted API, registration and UI code and deployment docs |
| Comparison table | | Ran the SQL in Supabase | Wrote the query and documented the results |
| Curated examples and failure gallery | | Review pending ("confidently wrong" wording to confirm with the instructor) | Wrote selection script, measured cases, drafted discussion |
| Tests, CI, live integration test, frozen-reference test | | Ran CI and the live integration test | Wrote the tests, workflows and helpers |
| Model card, dataset card, README | | Final review pending | Drafted |
| Engineering report | | Supplied project evidence and her personal reflection; final review pending | AI-assisted drafting |
| Video | | Recorded and presented; link added, access and duration not yet verified | AI-assisted script |

## AI-assistance log

AI assistance helped review requirements and draft code, tests, documentation, the engineering report and the video script, in the sessions recorded under [`ai-documentation/`](ai-documentation/). Emma must still complete her final review of the report and the model and dataset cards before submission.
