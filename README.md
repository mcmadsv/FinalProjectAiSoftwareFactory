# FinalProjectAiSoftwareFactory# AI Software Factory

This project automates software development using n8n, GitHub, Ollama and OpenAI Codex.

It implements Basic A and Basic B, using a simple Task Manager to demonstrate the development process.

## Setup

- Install Git, GitHub CLI, Codex CLI, uv, Docker and Ollama.
- Start n8n and Ollama with the llama3.2 model.
- Authenticate GitHub CLI and Codex CLI.
- Import the four workflows from the workflows folder.
- Configure the GitHub and Factory Runner credentials in n8n.

## Start the runner

Run the following commands in PowerShell, one at a time:

```powershell
$env:FACTORY_RUNNER_TOKEN = [guid]::NewGuid().ToString("N")
Set-Clipboard -Value $env:FACTORY_RUNNER_TOKEN
uv run runner.py
```

Use the generated token in the Factory Runner credential with the header name `X-Factory-Token`.

Publish all four workflows in n8n.

## Start the Task Manager

```powershell
uv run python -m http.server 8000 --directory task-manager
```

Open `http://localhost:8000`.

## Implemented features

- Task Manager homepage
- Create tasks
- Complete tasks
- Delete tasks
- Save tasks using localStorage

All five issues have been completed and merged into main.

The project runs locally and requires human approval before implementation and merging.