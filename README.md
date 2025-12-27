# Hugging Face Python Project Setup Guide

This README provides step-by-step instructions to set up a Python environment for using Hugging Face AI models using UV, a fast Python package manager. This setup allows you to run AI models locally on your computer with just a few lines of Python code.

## Project Overview

Hugging Face is an AI development platform hosting nearly 900,000 pre-trained AI models. This project demonstrates how to use these models for natural language processing tasks like text summarization.

## Installation Steps

### 1. Install UV

UV is a fast Python package manager and project manager.

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Or install via Homebrew (macOS):
```bash
brew install uv
```

Verify installation:
```bash
uv --version
```

### 2. Create Project Directory

Create and navigate to your project folder:
```bash
mkdir huggingface_project
cd huggingface_project
```

### 3. Initialize Python Project with UV

Initialize a new Python project:
```bash
uv init
```

This creates a `pyproject.toml` file with your project configuration.

### 4. Add Required Dependencies

Add the necessary libraries to your project:
```bash
uv add transformers torch
```

UV automatically creates and manages the virtual environment for you.

### 5. Open in VS Code

Install VS Code if needed from [code.visualstudio.com](https://code.visualstudio.com/)

Open your project in VS Code:
```bash
code .
```
