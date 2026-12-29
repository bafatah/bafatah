# Abdoul Fatakhou Ba, PhD

**AI Research Engineer** · [LinkedIn](https://www.linkedin.com/in/abdoul-fatakhou-ba-phd-7907a7124/) · [ResearchGate](https://www.researchgate.net/profile/Abdoul-Ba-4)

I build and deploy machine learning systems for real-time decision support. My research focuses on language models and efficient federated learning.

## [GitPlant](https://github.com/bafatah/GitPlant) · Flagship applied AI project

[**Try the interactive demo**](https://bafatah.github.io/GitPlant/) · [Explore the code](https://github.com/bafatah/GitPlant/tree/main/src) · [Review the experiments](https://github.com/bafatah/GitPlant/blob/main/docs/design.md#policy-comparison)

I built GitPlant to show how an industrial AI agent decides when to act, hold steady or ask for review. It forecasts SO₂, retrieves similar cases and records why it accepted or rejected each option.

On **200 held-out synthetic episodes**, the 10-minute forecast achieved a mean absolute error of **3.31 mg/m³**, compared with **8.38 mg/m³** for a baseline that repeats the latest reading.

In the demo, choose **Narrow safety margin** and switch between **Guarded** and **Nominal** to see how uncertainty changes the decision.

## Machine learning in production

- **Time-series forecasting.** Power plant operators use my forecasts every day to anticipate changes in emissions. I built the real-time service with Python, FastAPI and MySQL.
- **Model reliability.** I automated model validation and rollback. When a sensor fails, the service pauses forecasts and excludes faulty readings from retraining.
- **AI agents.** I built agents that use diagnostic tools to help operators distinguish sensor faults from real changes in operating conditions.

## Selected research

### [Case-Based Prompt Learning for SO₂ Pump Scheduling](https://doi.org/10.1007/978-3-032-33865-5_16) · ICCBR 2026

I led the development of a pump scheduler that uses past operating cases to guide a language model. In offline tests, it matched **98.6% of expert decisions**, compared with **80.8%** for a fixed-rule controller.

[Research code](https://github.com/bafatah/CBPL-code-paper) · [Decision rules](https://github.com/bafatah/CBPL-code-paper/blob/8afe339d0f6c1b018af1ac645c0c144bec416896/rules.py#L72-L94) · [Rule tests](https://github.com/bafatah/CBPL-code-paper/blob/8afe339d0f6c1b018af1ac645c0c144bec416896/tests/test_rules.py#L33-L49)

### [ProLoRA for Human Activity Recognition](https://doi.org/10.1109/MSN63567.2024.00144) · IEEE MSN 2024 · First author

We developed a way for wearable devices to adapt a shared model to each person’s movements. On HAR, our rank-two adapters use **9,484 trainable parameters** across three classifier layers while keeping 2.23 million classifier weights frozen.

[PyTorch implementation](https://github.com/bafatah/ProLoRA) · [Model architecture](https://github.com/bafatah/ProLoRA/blob/main/prolora/model.py)

### [FedQR: Communication-Efficient Federated Learning via QR Factorization](https://doi.org/10.1007/978-981-96-6951-6_30) · ICONIP 2024 · First author

In our non-IID MNIST experiment (α = 0.1), FedQR reached 97% accuracy in **36 communication rounds**, compared with about 100 for SCAFFOLD.
