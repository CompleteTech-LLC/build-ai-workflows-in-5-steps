<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="build-ai-workflows-in-5-steps by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech LLC** · [All repositories](https://github.com/CompleteTech-LLC) · [Contributing](https://github.com/CompleteTech-LLC/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/CompleteTech-LLC/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Build AI Workflows in 5 Steps

<!-- showcase:badges:start -->
![Language Python](https://img.shields.io/badge/language-Python-1E3A8A)
![Type Tutorial](https://img.shields.io/badge/type-Tutorial-005ADD)
![License MIT](https://img.shields.io/badge/license-MIT-64748B)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=4e194dd311fadba29e535e3edb95dd9f564c8d5aee41be64f7a8032bd80b4f8c -->
**Provider-agnostic Jupyter lesson on context priming, task decomposition and workflow crystallization, from goal image to code.**
<!-- showcase:tagline:end -->

</div>

---

## About

**A CompleteTech LLC lesson — from goal image to executable workflow code, in one notebook, any AI provider.**


[Open the lesson notebook](build_ai_workflows_in_5_steps.ipynb) · [Quick Start](#quick-start)

1. Start with the [target financial scorecard](assets/target_dashboard.png) for a fictional restaurant.
2. Load the synthetic [source PDF](assets/source_financial_pack.pdf) or view its [one-page preview](assets/source_financial_pack_preview.png).
3. Compare the generated workflow with the [reference flowchart source](assets/reference_workflow.mmd).

![Reference workflow from source intake through insight delivery](assets/reference_workflow.png)


This repository is a teaching notebook about a repeatable AI workflow design method, not a restaurant-finance product. The shipped example is just the lesson vehicle: a messy synthetic restaurant financial PDF goes in, a target scorecard image defines the end state, and the AI learns to design the transformation between them.

Watch an AI read the goal image, then the source document, then decompose the transformation into a workflow, render that workflow as Mermaid, and finally write reusable Python for the deterministic steps. By the end you've turned a messy PDF into an executable AI pipeline while learning the five-step method behind the lesson and the prompting patterns that transfer to other goal-image plus source-document problems.

If you want to follow the exact built-in example before swapping in your own files, open the lesson's default source PDF: [assets/source_financial_pack.pdf](assets/source_financial_pack.pdf).

## Install

```bash
# 1. Clone
git clone https://github.com/CompleteTech-LLC/build-ai-workflows-in-5-steps.git
cd build-ai-workflows-in-5-steps

# 2. Install the lesson dependencies in a local environment
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt ipykernel
```

## Quick Start

Copy the template to `.env` and enter a key for one provider.

```bash
cp .env.example .env
```

Open [the notebook](build_ai_workflows_in_5_steps.ipynb) in VS Code or Jupyter. Select the Python kernel from `.venv` and run the cells in order. Review the provider and model in the setup cell before running it. The notebook can select a provider from the available keys, and the setup cell lets you choose one explicitly.

## Usage

Open the notebook, scroll to **Cell 7 — YOUR INPUTS**, and change the two paths:

```python
TARGET_IMAGE = "path/to/your-goal.png"
SOURCE_DOC   = "path/to/your-source.pdf"
```

Re-run. The whole workflow retargets. Try:

- A Slack thread screenshot + a meeting transcript → action-item extractor
- A finished report PDF + raw interview notes → report-drafting workflow
- A filled-out form screenshot + a source database dump → form-filling agent

## Notes

### The default example

- **Goal:** a financial health and tax-readiness dashboard image in [assets/target_dashboard.png](assets/target_dashboard.png)
- **Source:** a synthetic one-page financial pack for **Sample Bistro & Co.** in [assets/source_financial_pack.pdf](assets/source_financial_pack.pdf)
- **Lesson objective:** have the AI infer the workflow that can transform the source into the goal, then crystallize that workflow into executable Python

The notebook deliberately uses a source document with realistic friction: non-calendar fiscal periods, negative revenue conventions, ambiguous line items like owner salary, and messy PDF extraction. Those edge cases are part of the lesson, because they force the AI to surface judgment points instead of pretending the input is clean.

### What you'll learn

1. **Context Priming** — load your goal and source into the AI in stages
2. **Task Decomposition** — have the AI design a repeatable workflow with a structured execution contract
3. **Visual Workflow Design** — render the workflow as a Mermaid diagram
4. **Workflow Crystallization** — turn the workflow into executable code so future runs skip the expensive AI calls

### Audience

Total beginners (no Python experience) through experienced developers. The notebook ships with a collapsed adapter cell and inline "under the hood" sidebars so both audiences can get value from the same file.

### What you need

- **Python 3.10+**
- **One API key** from Anthropic, OpenAI, or Google (not all three)
- **VS Code with the Python + Jupyter extensions**, or classic JupyterLab, or Google Colab

### Getting an API key

| Provider | Key setup |
|---|---|
| Anthropic (Claude) | [Anthropic Console](https://console.anthropic.com/settings/keys) |
| OpenAI (GPT) | [OpenAI Platform](https://platform.openai.com/api-keys) |
| Google (Gemini) | [Google AI Studio](https://aistudio.google.com/apikey) |

### Models and usage

The lesson's checked-in defaults are `claude-opus-4-6`, `gpt-5.4`, and `gemini-3.1-pro-preview`. Change `PROVIDER` and `MODEL` in the setup cell if your account needs a different model. Model availability, rates, and trial terms depend on your provider and account. Check those before running the notebook. Its built-in rate table is a snapshot used for estimates.

### Repo layout

```text
build-ai-workflows-in-5-steps/
├── build_ai_workflows_in_5_steps.ipynb   # the lesson, 29 cells
├── README.md                              # you are here
├── LICENSE                                # MIT © 2026 CompleteTech LLC
├── requirements.txt                       # 5 dependencies
├── .env.example                           # template for your API key
├── .gitignore
├── assets/
│   ├── completetech_logo.jpg / .svg
│   ├── target_dashboard.png               # default goal (swappable)
│   ├── source_financial_pack.pdf          # default source (swappable)
│   ├── source_financial_pack_preview.png  # README preview of the default source PDF
│   ├── reference_workflow.mmd             # hand-authored Mermaid for comparison
│   └── reference_decomposition.md         # hand-authored decomposition for comparison
└── scripts/
    ├── build_notebook.py                  # regenerates the .ipynb from Python source
    ├── generate_assets.py                 # regenerates the synthetic PDF + dashboard
    └── README.md                          # how to use the build scripts
```

See the [build and asset notes](scripts/README.md) to regenerate the notebook or its example files.

### What this notebook deliberately doesn't teach

- **Prompt caching.** Production workflows should use `cache_control` blocks on Anthropic and automatic caching on OpenAI/Gemini for 75–90% discounts on repeated context. Out of scope for the primer.
- **Streaming.** Blocking calls only, for simplicity.
- **Multi-agent orchestration.** The workflow is sequential. Production systems often fan out to parallel agents.
- **Evaluation.** We don't score the decomposition against ground truth. Production LLM workflows need evals.

Pointers to all four are in the Citations cell at the end of the notebook.

### Feedback and contributions

Issues and pull requests welcome. If you build something interesting with a swapped-in source document, we'd love to see it.

---

**© 2026 CompleteTech LLC** — [complete.tech](https://complete.tech)

## License

Source code is licensed under the **MIT License**. See [LICENSE](LICENSE).

The **method and teaching material** — the integration and pedagogical sequencing of goal-first context priming, source priming, structured decomposition, Mermaid visualization, and code crystallization — are © 2026 CompleteTech LLC. You may freely use, adapt, and teach from this content; attribution to CompleteTech LLC is appreciated.

The individual prompt engineering techniques are drawn from published research and vendor documentation cited in the final cell of the notebook. This lesson's contribution is the *integration* of those techniques into a single repeatable methodology.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
