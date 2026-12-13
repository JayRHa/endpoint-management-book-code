<!-- jr-brand:start -->
<p align="center">
  <a href="https://jannikreinhard.com/">
    <img src="https://raw.githubusercontent.com/JayRHa/.github/main/assets/readme/brand-header.png" alt="Jannik Reinhard — I help enterprises ship secure AI agents" width="100%">
  </a>
</p>
<p align="center">
  <a href="https://jannikreinhard.com/">Website</a> ·
  <a href="https://www.linkedin.com/in/jannik-r/">LinkedIn</a> ·
  <a href="https://x.com/jannik_reinhard">X</a> ·
  <a href="https://www.youtube.com/@jannikreinhard">YouTube</a>
</p>
<!-- jr-brand:end -->

# Endpoint management book code

**Type:** Book companion · **Status:** Community project

<a id="about-this-repository"></a>

## Overview

Companion examples for endpoint management, Microsoft Graph, automation, remediation and AI-assisted administration.

This repository contains runnable examples for endpoint management, Microsoft Graph, automation, remediation and AI-assisted administration.

<a id="start-here"></a>

## Quickstart

Install [the Python dependencies](requirements.txt) for Graph and AI Search in a virtual environment. The [Copilot listing](copilot/copilot.py) uses the historical `openai.ChatCompletion` interface and a 2023 preview endpoint. Treat it as a reference for the book. Its API is incompatible with current OpenAI clients. Check permissions and service versions before adapting any listing.

| Area | Examples |
| --- | --- |
| [Microsoft Graph](graph/) | Batch requests, report export and PowerShell examples |
| [Remediation](remediation/) | Temporary-file cleanup, Wi-Fi repair, inventory and toast notifications |
| [Automation](automation/) | Send reports from an automation workflow |
| [AI Search](aiSearch/) | Create a data source for search-based scenarios |
| [Copilot](copilot/) | PowerShell and Python examples |

Clone the repository and open the folder that matches the topic you are working on:

```bash
git clone https://github.com/JayRHa/endpoint-management-book-code.git
cd endpoint-management-book-code
```

Each example is intentionally independent. Review the required Microsoft Graph permissions and replace placeholder values before running it in your environment.

## License

This project is available under the terms in [LICENSE](LICENSE).

<!-- jr-brand-footer:start -->
---

[Articles and guides](https://jannikreinhard.com/) · [Repository index](https://github.com/JayRHa/.github/blob/main/REPOSITORIES.md)
<!-- jr-brand-footer:end -->
