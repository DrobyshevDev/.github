# DrobyshevDev

Open-source libraries and a course on machine learning, LLM agents and operational decisions. Maintained by [Denis Drobyshev](https://github.com/DenisDrobyshev).

Website: [drobyshevdev.github.io](https://drobyshevdev.github.io/), also [in Russian](https://drobyshevdev.github.io/ru/).

## Projects

| Project | What it is | Install |
|---|---|---|
| [praxis](https://github.com/DrobyshevDev/praxis) | Legal assistant for Russian law that checks every citation | `docker compose up app` |
| [mlango](https://github.com/DrobyshevDev/mlango) | Framework for ML projects, modelled on Django | `pip install "mlango[sklearn]"` |
| [glia](https://github.com/DrobyshevDev/glia) | Small library for building LLM agents | `pip install glia-agents` |
| [decisionrl](https://github.com/DrobyshevDev/decisionrl) | Reinforcement learning for pricing, inventory, queues and other operational problems | `pip install decisionrl` |
| [stadion](https://github.com/DrobyshevDev/stadion) | Benchmark that compares an agent with a classical method and the exact optimum | `pip install stadion-rl` |
| [lemma](https://github.com/DrobyshevDev/lemma) | Free course on ML, DL and RL, 27 modules | [read online](https://drobyshevdev.github.io/lemma/) |

### praxis

Answers questions about Russian law and cites the articles the answer is based on. Search combines BM25 with dense embeddings and a cross-encoder reranker, and an NLI model checks that each cited article supports the statement. Without an LLM key the answer is the text of the relevant articles; with a key, the generated answer goes through the same check.

The repository includes six codes (civil, tax, labour, criminal, housing and administrative offences; the civil code has 1,712 articles and 4,717 provisions), the Consumer Protection Act and a graph of cross-references between articles. The texts come from Wikisource and are marked as not yet checked against the official publication on pravo.gov.ru. Court practice is limited to 148 paragraphs of Supreme Court Plenum rulings, each linked to the articles it interprets.

On an 18-question test set, search over the full civil code gives recall@5 0.92 and MRR 0.94. These figures were measured on a GPU; CI checks the offline variant.

```bash
docker compose up app        # http://localhost:8077, no keys needed
```

Python 3.12, FastAPI, Docker. [Documentation](https://drobyshevdev.github.io/praxis/), [releases](https://github.com/DrobyshevDev/praxis/releases). Apache-2.0.

### mlango

A framework for ML projects, built the way Django is built for web apps. Datasets, models, agents and evaluations are declared as classes; mlango runs and versions them, stores the results and shows them in an admin panel. One class gives an admin page, an API endpoint, a migration and a CLI command.

```bash
pip install "mlango[sklearn]"
mlango startproject myproject
```

Models and LLM agents share one metadata store, one admin panel and one evaluation system.

Python 3.10+. [Documentation](https://drobyshevdev.github.io/mlango/), [PyPI](https://pypi.org/project/mlango/). MIT.

### glia

A small library for LLM agents. Model calls, tool calls and state changes are plain objects that can be logged, saved and replayed, and the agent loop is a single file. Tools, structured output, context compaction, checkpoints, guardrails, subagents and evaluations are optional modules.

```bash
pip install glia-agents
```

Python 3.10+, no required dependencies. [Documentation](https://drobyshevdev.github.io/glia/), [PyPI](https://pypi.org/project/glia-agents/). MIT.

### decisionrl

Reinforcement learning for operational problems: pricing, inventory, energy, queues and supply chains. 32 algorithms and 24 environments, 9 of them applied. Each applied environment comes with a classical operations-research method, and the README compares the trained policy with it, including the cases where the classical method is already optimal.

```bash
pip install decisionrl
```

Python 3.9+. [Documentation](https://drobyshevdev.github.io/decisionrl/), [PyPI](https://pypi.org/project/decisionrl/). MIT.

### stadion

Six operational problems: inventory, pricing, queue admission, a battery, a two-level supply chain, and pricing and ordering together. An agent is compared with the classical operations-research method, tuned on separate seeds, and with the exact optimum from dynamic programming. The score is placed between those two and comes with a bootstrap confidence interval.

The gap between the classical method and the optimum ranges from 0.4% for inventory, where the newsvendor formula is already close to optimal, to 26.6% for the battery. `stadion verify` checks each dynamic program by simulating the policy it produces, and CI runs it on every push.

```bash
pip install stadion-rl
```

Python 3.10+. [PyPI](https://pypi.org/project/stadion-rl/). MIT.

### lemma

A free course on machine learning, neural networks, reinforcement learning and recommender systems: 27 modules, from means and baselines to reproducing a recent paper. A lot of it is about checking results: the first module covers baselines and confidence intervals before any model is trained.

The course is in Russian and English. The notebooks run on a CPU in seconds and are executed in CI on Linux and Windows.

[drobyshevdev.github.io/lemma](https://drobyshevdev.github.io/lemma/). Text CC BY 4.0, code MIT.

## Contributing

Issues and pull requests are welcome. Each repository has a `CONTRIBUTING.md`, its own or the [organisation default](https://github.com/DrobyshevDev/.github/blob/master/CONTRIBUTING.md), with the checks CI runs. Please report security issues through [private vulnerability reporting](https://github.com/DrobyshevDev/.github/blob/master/SECURITY.md) instead of a public issue.

Documentation is written in English and Russian.
