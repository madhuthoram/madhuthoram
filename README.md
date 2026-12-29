# Hi, I'm Madhu Thoram 👋

**M.Tech Computer Science student at IIT Kanpur (Class of 2027).** I work on machine learning and backend systems.
What I enjoy most is finding out how things fail: I kill my own servers mid-payment, and check whether a model knows when it is wrong.

## Projects I'd show you first

| Project | The question | What I found |
|---|---|---|
| [**workflow-engine**](https://github.com/madhuthoram/workflow-engine)<br>Python, PostgreSQL | Can an order survive a server crash without charging the customer twice? | With servers being killed during 2,000 orders, a simple retry made 58 extra charges. This engine made **0**. |
| [**nasdaq-order-book**](https://github.com/madhuthoram/nasdaq-order-book)<br>C++20 | Can every stock's order book be rebuilt from a full Nasdaq day without one mistake, and fast? | 268.7 million messages at **78 ns** each, 3 times as fast as standard C++ containers. A second book agreed after every order message. |
| [**text-to-sql-agent**](https://github.com/madhuthoram/text-to-sql-agent)<br>Python, two local 7B models | Can an AI that queries databases say "I'm not sure" instead of guessing? | Wrong answers fall from 29% to **20%**, and it still answers **74%** of the questions. The first version answered 52%. |
| [**agent-permission-gateway**](https://github.com/madhuthoram/agent-permission-gateway)<br>Python, AI agent security | Can plain code stop a tricked AI agent from sending your money or data to a stranger? | With the attacker in full control, **6 of 929** benchmark attacks get through, instead of all 929. The limit: a person who approves everything makes it useless. |
| [**old-logs-vs-ab-test**](https://github.com/madhuthoram/old-logs-vs-ab-test)<br>Python, causal inference | Can old recommendation logs replace an A/B test? | **Not on this data.** The standard best method approved 7 new ideas, and 6 of them were really worse. |
| [**fraud-scoring-engine**](https://github.com/madhuthoram/fraud-scoring-engine)<br>FastAPI, Redis, LightGBM | Can card fraud be scored in milliseconds, with a reason for each decision? | Catches **57%** of fraud at 1% false alarms on later data, up from 45%, by remembering confirmed fraud. On cards with no earlier fraud the gain is small. At 1,000 requests a second, 99% of replies came within 11 ms. |
| [**speech-noise-suppression**](https://github.com/madhuthoram/speech-noise-suppression)<br>PyTorch, ONNX, C | Can a neural noise filter be small enough for a phone? | A **300 KB** model raises speech quality (PESQ) from 1.97 to **2.92**, against 2.31 for a classic filter. |
| [**uplift-offer-targeting**](https://github.com/madhuthoram/uplift-offer-targeting)<br>SQL, Python | Who buys *because* of an ad, and who would have bought anyway? | Across 14 million users, the top 10% bring **89%** of the extra purchases. |

Each project has a README with the tests, the numbers and what did *not* work.

## Right now

- 🔬 **M.Tech thesis:** an AI agent for cardiac MRI, and how to measure when its answers can be trusted
- 🔐 **Before this:** AI Security Intern at Qualcomm (May to July 2026)

## Tools I use

**Languages:** Python, C++, SQL &nbsp;·&nbsp; **ML:** PyTorch, scikit-learn, LightGBM &nbsp;·&nbsp; **Backend:** FastAPI, PostgreSQL, Redis, Docker

## Say hello

[LinkedIn](https://www.linkedin.com/in/madhu-thoram-2a8a891aa) &nbsp;·&nbsp; [madhuthoram031@gmail.com](mailto:madhuthoram031@gmail.com)
