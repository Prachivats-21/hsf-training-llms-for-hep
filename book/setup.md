# Setup

:::{admonition} Overview
:class: note
This page describes what learners need to install and configure as they work
through the module.

If you are a contributor building or editing the textbook itself rather than
taking the course, follow the build instructions in the repository's
[README](https://github.com/hsf-training/hsf-training-llms-for-hep/blob/main/README.md)
instead.
:::

## Prerequisites by course stage

You do **not** need to install everything before starting:

- **Early chapters (*Introduction*, *Prompt Engineering*, and *LLM output validation*):** Can be followed with a web browser and a browser-based AI chat assistant—no local Python packages required.
- **Local Python exercises:** Require **Python 3.11 or newer** (64-bit; **Python 3.11–3.14** is recommended for reliable pre-built wheels) and an isolated virtual environment.
- **Toolkit chapters:** Require **Git** (`git`), a Unix-style terminal (`bash` or `zsh`), the Toolkit Python packages, and a terminal-based coding agent.
- **Windows users:** For the Toolkit material, we recommend **WSL2 (Ubuntu)** so that shell commands, virtual environments, and terminal coding agents work identically to macOS and Linux. Native PowerShell or Git Bash also work for Python steps, with minor differences noted in troubleshooting.

You do **not** need JupyterLab, Jupyter Book, or Node.js to follow the course as a learner.

## Set up a Python environment

Use a virtual environment so the course packages stay isolated from your system Python.

### Option A: `venv` + `pip` (default)

If Python 3.11+ is already installed, create and activate a virtual environment in your working directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On native Windows PowerShell (outside WSL2), activate with `.venv\Scripts\Activate.ps1`.

### Option B: Miniforge (alternative)

If you do not have Python 3.11+ installed, or prefer Conda environments on Windows or a shared cluster, install [miniforge](https://github.com/conda-forge/miniforge) and create a dedicated environment:

```bash
conda create -n llm-hep python=3.11 -y
conda activate llm-hep
```

## Install Toolkit Python packages

When you reach the **Toolkit** section, activate your environment and install the Python packages used in the exercises:

```bash
pip install uproot awkward hist numpy pytest
```

:::{admonition} Note on `requirements.txt`
:class: note
Do **not** run `pip install -r requirements.txt` as a learner. That file in the repository root lists `jupyter-book` and related packages needed only by contributors building the website.
:::

## AI coding assistants

### Browser-based AI chat (early chapters)

A browser-based AI chat (such as ChatGPT, Claude, or an institutional assistant) is sufficient for the early chapters.

### Terminal coding agents (Toolkit chapters)

The Toolkit exercises use a terminal-based coding agent. We use **[OpenCode](https://opencode.ai/docs/)** as our primary example (though tools such as Claude Code or Codex also work):

```bash
# macOS, Linux, or Windows WSL2
curl -fsSL https://opencode.ai/v2/install | bash
```

After installing, launch `opencode` inside a project directory and use `/connect` and `/models` to choose a provider (an API key, a supported subscription, or a local model such as Ollama). See the [OpenCode documentation](https://opencode.ai/docs/) and [provider guide](https://opencode.ai/docs/providers/) for platform-specific options and current setup details.

:::{admonition} Credential safety
:class: warning
Do not paste secrets or API keys into prompts, and never commit them to Git or tracked repository files (`opencode.json`, `AGENTS.md`, or notes files). Avoid giving an agent unnecessary access to SSH credential files or grid proxy credentials (`x509up_*`), and never print, log, or include secrets in generated or tracked files.
:::

## Quick AI-assisted workflow example

Once your Toolkit Python environment is active, you can use an AI assistant to generate a small check script, run it locally, and verify the output before moving on to the full `toy-dimuon` repository in the [AGENTS.md chapter](toolkit/01-agents-md.md).

**Example prompt:**

> Write a small Python script `check_events.py` using `awkward` that creates a jagged array of muon `pt` values in GeV for two events (`[[25.0, 40.0], [15.0]]`), computes the per-event sum of muon transverse momentum (`muon_pt_sum`), and prints the result.

**Generated code (`check_events.py`):**

```python
import awkward as ak

muon_pt = ak.Array([[25.0, 40.0], [15.0]])
muon_pt_sum = ak.sum(muon_pt, axis=1)
print("Per-event muon pT sums [GeV]:", muon_pt_sum)
```

**Run it:**

```bash
python check_events.py
```

**Expected output:**

```text
Per-event muon pT sums [GeV]: [65, 15]
```

**Verify the logic:** Check by hand that the per-event sum of muon transverse momentum (not hadronic $H_T$) is `25.0 + 40.0 = 65.0` for Event 0 and `15.0` for Event 1 (rather than collapsing both events to `80.0` via a missing `axis=1`), or run a one-line check:

```bash
python -c "import awkward as ak; assert ak.sum(ak.Array([[25.0, 40.0], [15.0]]), axis=1).tolist() == [65.0, 15.0]"
```

## Verify your setup

### Baseline check (local Python exercises)

```bash
python --version   # expect 3.11 or newer
```

### Toolkit check (before starting the Toolkit section)

With your virtual environment activated:

```bash
git --version
pytest --version
python -c "import uproot, awkward, hist, numpy; print('Toolkit packages OK')"
```

If you installed OpenCode for the Toolkit exercises, also check:

```bash
opencode --version
```

:::{admonition} Trouble installing?
:class: dropdown
- **Installed `jupyter-book` or `ModuleNotFoundError: No module named 'uproot'`:** You likely ran `pip install -r requirements.txt` instead of `pip install uproot awkward hist numpy pytest`. Run the Toolkit `pip install` command inside your active learner environment.
- **Packages missing after opening a new terminal:** Reactivate your environment first (`source .venv/bin/activate`, `conda activate llm-hep`, or `.venv\Scripts\Activate.ps1` on Windows PowerShell).
- **Windows shell or symlink errors:** Bash heredoc snippets (`cat <<'EOF'`) and symlinks (`ln -s`) in the Toolkit exercises expect a Unix shell. Use **WSL2 (Ubuntu)**, or use Git Bash for Python/Git steps and enable `core.symlinks` if needed.
- **Shared HEP clusters (e.g., `lxplus` or CVMFS):** Do not install packages into the system or CVMFS Python. Create `.venv` in a writable user or work directory (`python3 -m venv ~/venvs/llm-hep`), or use a `miniforge` environment in your own space.
:::
