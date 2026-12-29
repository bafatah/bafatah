# Abdoul Fatakhou Ba, PhD

**AI Research Engineer** · [LinkedIn](https://www.linkedin.com/in/abdoul-fatakhou-ba-phd-7907a7124/) · [ResearchGate](https://www.researchgate.net/profile/Abdoul-Ba-4)

## Machine learning in production

I built and deployed a **real-time forecasting service** with Python, FastAPI and MySQL. Power plant operators use it daily to anticipate changes in sulphur dioxide (SO₂) levels and absorber pH.

I automated model validation and rollback. When a sensor fails, the service pauses forecasts and excludes faulty readings from bias correction and retraining.

My **AI agents** help operators investigate emissions alerts and distinguish sensor faults from changes in plant conditions.

## Selected research

### [Case-Based Prompt Learning for SO₂ Pump Scheduling](https://doi.org/10.1007/978-3-032-33865-5_16) · ICCBR 2026

I led the development of a pump scheduler that uses past operating cases to guide a language model. In offline tests, it matched **98.6% of expert decisions**, compared with **80.8%** for a fixed-rule controller.

[Research code](https://github.com/bafatah/CBPL-code-paper) · [Decision rules](https://github.com/bafatah/CBPL-code-paper/blob/8afe339d0f6c1b018af1ac645c0c144bec416896/rules.py#L72-L94) · [Rule tests](https://github.com/bafatah/CBPL-code-paper/blob/8afe339d0f6c1b018af1ac645c0c144bec416896/tests/test_rules.py#L33-L49)

### [ProLoRA for Human Activity Recognition](https://doi.org/10.1109/MSN63567.2024.00144) · IEEE MSN 2024 · First author

We developed a way for wearable devices to adapt a shared model to each person’s movements. On HAR, our rank-two adapters use **9,484 trainable parameters** across three classifier layers while keeping 2.23 million classifier weights frozen.

[PyTorch implementation](https://github.com/bafatah/ProLoRA) · [Model architecture](https://github.com/bafatah/ProLoRA/blob/main/prolora/model.py)

### [FedQR: Communication-Efficient Federated Learning via QR Factorization](https://doi.org/10.1007/978-981-96-6951-6_30) · ICONIP 2024 · First author

In our non-IID MNIST experiment (α = 0.1), FedQR reached 97% accuracy in **36 communication rounds**, compared with about 100 for SCAFFOLD.
