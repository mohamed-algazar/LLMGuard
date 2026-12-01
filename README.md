# LLMGuard

LLMGuard is an LLM Regression Detection System designed to monitor and evaluate the quality of LLM-powered features.

It addresses the problem of unexpected quality degradation when prompts or language models are modified. LLMGuard uses a **Golden Dataset** containing predefined test cases to evaluate the system's outputs and measure quality changes across different prompt or model versions.

By comparing evaluation results, it helps detect regressions before changes are deployed.

## Status

**Phase 1 — In Progress**

Defining the LLM feature under test: **Customer Support Email Classifier**.

The classifier takes a customer support email as input and returns:
- `category`: One of `billing`, `technical`, `account`, or `general`.
- `summary`: A one-sentence summary of the email.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/mohamed-algazar/LLMGuard.git
cd LLMGuard
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (PowerShell):**
```powershell
.venv\Scripts\activate.bat
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 4b. Install the package in editable mode

```bash
pip install -e .
```

### 5. Verify the installation

```bash
python -c "import pydantic; print(pydantic.__version__)"
pytest --version
```