# ai-agent
Autonomous AI web-browsing agent built with Python, browser-use, Playwright, and Google Gemini, featuring a local Gradio Web UI for real-time task execution and visual browser automation.
# Autonomous AI Browser Agent

An interactive, locally hosted AI web agent capable of navigating websites, extracting data, and executing multi-step browser workflows using natural language prompts.

## Tech Stack
- **Agent Framework:** `browser-use`
- **Browser Automation:** Playwright (Chromium)
- **LLM Integration:** Google Gemini API (`gemini-2.5-flash`)
- **Interface:** Gradio Web UI (Localhost)
- **Environment:** Python 3.11, `uv`

## Key Features
- **Natural Language Web Navigation:** Translates user prompts into real-time DOM actions, clicks, form inputs, and page extractions.
- **Visual Execution & Live Monitoring:** Launches an automated Chromium instance with real-time step-by-step progress tracking in a local browser dashboard (`127.0.0.1:7788`).
- **Multi-LLM Ready:** Configured via environment variables (`.env`) with seamless support for Google Gemini and other LLM providers.
