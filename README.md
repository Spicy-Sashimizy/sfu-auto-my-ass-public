# sfu-auto-my-ass — A ClaudeBox development environment template for AI-assisted software development with semantic code search

## Tech Stack
- **Docker/Docker Compose** (~40%) — Multi-container orchestration and service management
- **Shell/Bash** (~25%) — Container entry points and service orchestration scripts
- **Python** (~15%) — Pommel MCP server and language configurations
- **YAML** (~15%) — Dev container definitions and language grammar configs
- **JSON/Configuration** (~5%) — Settings and environment templates

## Architecture
The project consists of a containerized development environment with the following main components:

- **Development Container** — Main app container with multi-language runtime support (Python 3.13, Node.js 20, Go, Rust) and Claude Code CLI integration
- **PostgreSQL Service** — Managed database container with health checks
- **Redis Service** — Cache and message queue container with persistence
- **Pommel Semantic Search** — Code indexing and search daemon with MCP server integration for cross-project code discovery
- **Ollama Integration** — LLM embedding service for semantic code understanding
- **Supervisord** — Process manager for orchestrating container services (ollama-proxy, pommeld, pommel-agent)
- **Cloudflared Tunnel** — Optional secure tunnel for remote container access
- **Authentication Layer** — Persistent SSH and Git credential management with git-crypt encryption

## Key Features
- Multi-language development environment supporting 16+ programming languages
- Semantic code search across all ClaudeBox projects via Pommel
- Claude Code native CLI with auto-update support
- PostgreSQL database and Redis cache services pre-configured
- Cross-project code discovery through shared Docker network
- Persistent SSH and Git authentication across container restarts
- Git-crypt encrypted secrets management
- Code quality tools (Ruff linting, MyPy type checking) pre-installed
- GitHub OAuth integration via gh CLI
- MCP server exposing semantic search as AI tools

## Development Activity
Recent work has focused on:
- Migrating to native Claude Code installer with auto-update capability
- Adding CodePro quality tools (Ruff, MyPy) to the development environment
- Fixing OAuth configuration for GitHub integration
- Implementing persistent SSH/Git authentication for the container
- Setting up git-crypt encryption for secure secrets management

---
*Auto-generated portfolio view by ClaudeBox*
