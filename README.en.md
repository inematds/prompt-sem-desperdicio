# Prompts Without Waste

[English guide](guia/en/) · [English](README.en.md) · [Español](README.es.md)

## What it is

A kit for Claude Code and Codex users who want to identify which instructions lead to repeated work. It includes rewrite examples, an audit prompt, a Python inventory tool, and a before-and-after comparison template. The inventory tool runs locally on the files you select and uses the Python standard library.

- [Tips and a prompt to copy](DICAS.md)
- [Audit demonstration in the INEMA environment](AUDITORIA.md)
- [Build and measure from scratch](PLAYBOOK.md)
- [Comparison spreadsheet](kit/comparacao.csv)

## How much it costs

The guide and the kit are free. For the audit and the tests, you need access to Claude Code or Codex, and usage counts against your plan's limit. The Python inventory runs on your computer without using any AI. Check the plan's price on the official website.

- **🧠 AI:** Reads your rules, delivers the assessment, and runs the test task in both versions. All of this counts against your plan's limit.
- **⚙️ Software, no AI:** The Python inventory reads the files you choose and flags suspicious lines. It runs on your computer, with no internet and no API key.

## What’s in the kit

This kit helps you find the rules that make Claude Code or Codex repeat work and test a better version before changing anything. Here’s what you get:

**The main pieces**

- **[Instruction inventory](kit/auditar.py)**: reads the files you choose and shows their size and the lines with signs of excess, so you can evaluate them.
- **[Audit prompt to copy (in Portuguese)](DICAS.md)**: asks the agent for a report with evidence, risks, and tests, without applying any changes.
- **[Table of eight anti-patterns (in Portuguese)](DICAS.md)**: shows eight habits that can create waste, what to try instead, and what to keep.
- **[Comparison spreadsheet](kit/comparacao.csv)**: comes with ready-made columns for you to record acceptance, time, calls, tokens (processed text), and cost.

**What else is included**

- **[First diagnosis guide (in Portuguese)](PLAYBOOK.md)**: teaches you how to prepare the copies, compare the original rule with the new one, and decide which one stays.
- **[Rewrite example (in Portuguese)](DICAS.md)**: compares an overblown rule with a clearer version that keeps approval for risky actions.
- **[Practice file](exemplos/CLAUDE.md)**: comes with overblown rules and a candidate version, so you can test the inventory before using your own files.
- **[Demonstrated audit (in Portuguese)](AUDITORIA.md)**: shows what a real read of five files found and what still needs to be measured.

## Setup

Use Python 3.9 or later. Run the following commands from the repository folder.

```bash
python3 kit/auditar.py exemplos/CLAUDE.md
python3 kit/auditar.py ~/.claude/CLAUDE.md /caminho/do/projeto/CLAUDE.md
```

Select only the files you intend to analyze. The program reports file sizes, hashes, and line numbers for potential issues. A human reviewer decides whether the flagged instructions are excessive. The CLI writes to stdout and runs without an API key. The report may reveal file paths. Summarize the results before sharing them.

## The process from start to finish

1. 🧠 Choose a representative task and write down what it needs to deliver.
2. ⚙️ Run `python3 kit/auditar.py arquivo.md` and review only the relevant lines.
3. 🧠 In an up-to-date version of Claude Code, run `/doctor prompt-audit` in the project session. Ask for a diagnosis only and decline any edits. For a custom agent built with Claude Platform, `/claude-api prompt-audit` reviews prompts and tool descriptions, and `/claude-api harness-audit` reviews the implementation around the model.
   In the audited environment, the first run timed out and the second returned a report. The local inventory and the prompt in DICAS.md can be used to continue.
4. 🧠 Pick a hypothesis, rewrite one rule in a copy, and use the same input for both versions.
5. ⚙️ Record every attempt in `kit/comparacao.csv`. Compare successful outcomes, elapsed time, calls, and usage per accepted result. Use the metrics available on your plan or in your environment.
