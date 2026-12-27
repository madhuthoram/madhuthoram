# Hi, I'm Madhu Thoram 👋

**M.Tech Computer Science student at IIT Kanpur (Class of 2027).** I work on machine learning and backend systems.
What I enjoy most is finding out how things fail: I kill my own servers mid-payment, and check whether a model knows when it is wrong.

## Projects I'd show you first

| Project | The question | What I found |
|---|---|---|
| [**workflow-engine**](https://github.com/madhuthoram/workflow-engine)<br>Python, PostgreSQL | Can an order survive a server crash without charging the customer twice? | With servers being killed during 2,000 orders, a simple retry made 58 extra charges. This engine made **0**. |
| [**old-logs-vs-ab-test**](https://github.com/madhuthoram/old-logs-vs-ab-test)<br>Python, causal inference | Can old recommendation logs replace an A/B test? | **Not on this data.** The standard best method approved 7 new ideas, and 6 of them were really worse. |
| [**fraud-scoring-engine**](https://github.com/madhuthoram/fraud-scoring-engine)<br>FastAPI, Redis, LightGBM | Can card fraud be scored in milliseconds, with a reason for each decision? | Catches **45%** of fraud at 1% false alarms on later, unseen data. In three load tests at 1,000 requests a second, 99% of replies came within 20 ms. |
| [**speech-noise-suppression**](https://github.com/madhuthoram/speech-noise-suppression)<br>PyTorch, ONNX, C | Can a neural noise filter be small enough for a phone? | A **0.86 MB** model raises speech quality (PESQ) from 1.97 to 2.67, against 2.31 for a classic filter. |
| [**uplift-offer-targeting**](https://github.com/madhuthoram/uplift-offer-targeting)<br>SQL, Python | Who buys *because* of an ad, and who would have bought anyway? | Across 14 million users, the top 10% bring **89%** of the extra purchases. |

Each project has a README with the tests, the numbers and what did *not* work.

## Right now

- 🔬 **M.Tech thesis:** an AI agent for cardiac MRI, and how to measure when its answers can be trusted
- 🔐 **Before this:** AI Security Intern at Qualcomm (May to July 2026)
- 🛠️ **Building:** a text-to-SQL agent that says "I'm not sure" instead of guessing, and an order book in C++ that replays a full Nasdaq trading day

## Tools I use

**Languages:** Python, C++, SQL &nbsp;·&nbsp; **ML:** PyTorch, scikit-learn, LightGBM &nbsp;·&nbsp; **Backend:** FastAPI, PostgreSQL, Redis, Docker

## Say hello

[LinkedIn](https://www.linkedin.com/in/madhu-thoram-2a8a891aa) &nbsp;·&nbsp; [madhuthoram031@gmail.com](mailto:madhuthoram031@gmail.com)
