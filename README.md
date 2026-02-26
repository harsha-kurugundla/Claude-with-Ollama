# Claude-with-Ollama

Integrate Claude with Ollama

## Setup Steps
1. Install Ollama:
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```
2. Install free models such as gpt-oss:20b or glm-4.7-flash:
   ```bash
   ollama pull gpt-oss:20b
   ollama pull glm-4.7-flash
   ```
3. Install Claude:
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
4. Run Claude with Ollama:
   ```bash
   ollama launch claude --model gpt-ass:20b
   ```

## Overview
Claude-with-Ollama is a project that enables integration between Anthropic's Claude AI and Ollama, allowing you to leverage Claude's capabilities through the Ollama platform.

## Features
- Seamless integration of Claude with Ollama
- Easy setup and configuration
- Example usage scripts

## Usage
- Start Ollama and ensure Claude is available.
