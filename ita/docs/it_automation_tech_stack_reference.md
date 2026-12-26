# IT Automation Tech Stack Reference

## Backend & Web Layer

| Tech | What It Does | Why Use It for IT Automation |
| :--- | :--- | :--- |
| **Python** | General-purpose language with strong standard libraries (`subprocess`, `asyncio`, `ssl`, `pathlib`) and broad ecosystem support. | Fast to write and maintain for glue code that bridges tickets/APIs, databases, and OS-level remote executors. |
| **FastAPI** | Modern Python web framework for building HTTP APIs using type hints and OpenAPI docs. | Gives your team clear endpoints, auto-generated Swagger/OpenAPI docs (`/docs`) for internal consumers, and predictable error responses. |
| **Uvicorn** | ASGI web server that actually runs FastAPI applications and handles connections. | Lightweight, fast, and standard for serving async Python APIs locally or behind an internal reverse proxy. |

## Data Validation & UI

| Tech | What It Does | Why Use It for IT Automation |
| :--- | :--- | :--- |
| **Pydantic** | Runtime data parsing, validation, and serialization library built on Python type annotations. | Catches bad hostnames, missing parameters, or malformed PowerShell JSON output before jobs run or hit your DB. |
| **Jinja2** | Server-side templating engine for HTML or text files. | Lets you render simple support consoles without a heavy JS build chain, or generate consistent config/script templates. |
| **HTML, CSS, JavaScript** | Standard browser technologies for markup, layout, and client interactivity. | Enough for a clean internal dashboard (triggering actions, viewing job status, reading logs) with zero framework churn. |

## Persistence

| Tech | What It Does | Why Use It for IT Automation |
| :--- | :--- | :--- |
| **SQLite** | Embedded, file-based SQL database engine. | Zero DB server to patch or host; ideal for single-node internal tools, job history, and audit trails. |
| **SQLAlchemy** | Python SQL toolkit and ORM for mapping tables, queries, and transactions. | Keeps queries structured and parameterized (safer against SQL injection) and leaves a clean migration path if you ever outgrow SQLite. |

## Windows Automation & Remote Management

| Tech | What It Does | Why Use It for IT Automation |
| :--- | :--- | :--- |
| **PowerShell 5.1** | Built-in Windows scripting shell and automation framework. | Universally available on Windows endpoints without extra installs; great for services, registry checks, event logs, and structured JSON output. |
| **Windows Batch** | Legacy `cmd.exe` scripting format. | Useful only as tiny entrypoints/shims (e.g., launching a `.ps1` or setting env vars) where `cmd.exe` is already expected. |
| **PsExec** | Sysinternals utility for executing processes on remote Windows machines. | Handy for emergency/legacy break-glass tasks, though generally less auditable and cleaner to replace with WinRM or SSH where possible. |
| **OpenSSH** | SSH client/server suite (including support on modern Windows). | Standardizes key-based remote access and file transfer across mixed OS environments with familiar firewall/key management. |
| **WinRM / CIM** | Windows remote management protocol and Common Information Model management layer. | Native Windows remoting for inventory, CIM queries/methods, and scripted admin tasks without needing third-party agents. |

## Observability, Testing & Supply-Chain Security

| Tech | What It Does | Why Use It for IT Automation |
| :--- | :--- | :--- |
| **Syslog over TLS** | Encrypted transport (typically TCP/6514) for forwarding structured event logs to a collector. | Protects sensitive operational logs (usernames, hostnames, failure reasons) in transit and centralizes support audit trails. |
| **pytest** | Python test runner with fixtures and concise assertions. | Makes it easy to test parsers, permission checks, and DB logic locally before touching real endpoints. |
| **HTTPX** | Modern sync/async HTTP client for Python (with ASGI test support). | Lets you test FastAPI routes in-process and call external webhooks/APIs with explicit timeouts. |
| **cryptography** | Python cryptographic library for encryption, signing, and TLS/X.509 helpers. | Avoids rolling custom crypto when encrypting stored tokens/credentials or handling certificates. |
| **pip-audit** | Dependency scanner that checks Python packages against known vulnerability advisories. | Catches vulnerable third-party libraries in CI/CD before an internal tool ships. |