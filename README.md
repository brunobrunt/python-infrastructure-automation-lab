
# Python Mastery – Infrastructure Automation & AI

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Platform](https://img.shields.io/badge/Platform-Rocky%20Linux-red)
![Focus](https://img.shields.io/badge/Focus-Infrastructure%20Automation-green)

## Project Overview

A progressive, hands-on Python learning and engineering project
focused on Linux infrastructure automation, DevOps, Kubernetes,
API development, generative AI and agentic AI.

This project bridges foundational Python programming and
practical infrastructure engineering through incremental
exercises, automation scripts, testing, troubleshooting and
production-oriented engineering practices.

## Objectives

- Develop strong Python programming fundamentals.
- Automate repetitive Linux administration tasks.
- Build infrastructure monitoring and health-check tools.
- Develop log analysis and incident reporting solutions.
- Integrate Python with REST APIs and FastAPI.
- Automate DevOps and Kubernetes operational workflows.
- Build AI-powered infrastructure analysis tools.
- Develop secure, human-supervised AI operations assistants.
- Maintain professional technical documentation and testing.

## Learning Methodology

The project follows an incremental learning approach:

Learn → Understand → Write → Test → Debug → Explain → Document → Repeat

Each major concept is supported by:

- ELI10 explanations.
- Practical infrastructure examples.
- Independent coding exercises.
- Input and output validation.
- Troubleshooting and debugging.
- Knowledge assessments.
- Living technical documentation.


## Phase 0 – Infrastructure Architecture

The development environment uses a secure Rocky Linux
virtual machine hosted on Microsoft Hyper-V, with separate
network interfaces for internet connectivity and management.

```mermaid
flowchart TD
    A["Windows 11 Workstation"]
    B["Microsoft Hyper-V<br/>Generation 2 | UEFI | Secure Boot"]

    A --> B

    subgraph VM["python-lab01 — Rocky Linux 10.3"]
        direction TB

        C["2 vCPU | 2–4 GB Dynamic RAM<br/>40 GB Virtual Disk"]

        D["Python 3.12"]
        E["Python Virtual Environment"]
        F["Git and GitHub CLI"]
        G["Project Repository"]
        H["SELinux | firewalld | SSH Hardening"]

        C --> D
        C --> F
        D --> E
        F --> G
        E --> H
        G --> H
    end

    B --> C

    H --> I["eth0 — NAT<br/>DHCP"]
    H --> J["eth1 — Internal Network<br/>Static IP"]

    I --> K["Internet and GitHub"]
    J --> L["MobaXterm / SSH Management"]

    classDef host fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef guest fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef network fill:#fef3c7,stroke:#d97706,color:#111827
    classDef security fill:#f3e8ff,stroke:#9333ea,color:#111827

    class A,B host
    class C,D,E,F,G guest
    class I,J,K,L network
    class H security
```

### Architecture Design Principles

- Isolated Linux development environment.
- Separate internet and management network interfaces.
- Secure SSH public key authentication.
- SELinux and firewall protection.
- Isolated Python dependencies.
- Git-based version control and collaboration.
- Sanitized public infrastructure documentation.

For detailed implementation and validation, see
[Phase 0 – Environment Setup](docs/eli10/00-environment-setup.md).



## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Primary programming language |
| Rocky Linux 10.3 | Linux development environment |
| Windows 11 | Development workstation |
| Hyper-V | Virtualization platform |
| MobaXterm | SSH and remote terminal access |
| Vim | Linux text editor |
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| GitHub CLI | GitHub workflow automation |
| Python venv | Dependency isolation |
| pytest | Automated testing (planned) |
| FastAPI | REST API development (planned) |
| Kubernetes | Infrastructure automation (planned) |
| Ollama | Local AI integration (planned) |
| n8n | Workflow orchestration (planned) |
| GitHub Actions | Continuous integration (planned) |

## Learning Roadmap

| Phase | Learning Focus | Practical Deliverable | Status |
|---|---|---|---|
| 0 | Environment setup | Secure Python development lab | In progress |
| 1 | Python fundamentals | Basic server health checker | Planned |
| 2 | Linux automation | System health monitor | Planned |
| 3 | Data processing and reliability | Log analyzer and incident reporter | Planned |
| 4 | Intermediate Python | Modular infrastructure toolkit | Planned |
| 5 | REST APIs and FastAPI | Incident management API | Planned |
| 6 | DevOps and Kubernetes | Kubernetes monitoring toolkit | Planned |
| 7 | Generative AI | AI-powered incident analyzer | Planned |
| 8 | Agentic AI | Secure read-only operations assistant | Planned |

## Repository Structure

    python-infrastructure-automation-lab/
    ├── README.md
    ├── .gitignore
    ├── docs/
    │   ├── eli10/
    │   ├── incident-register.md
    │   └── learning-progress.md
    ├── exercises/
    ├── projects/
    ├── scripts/
    └── tests/

## Development Workflow

Feature branch
→ Local development
→ Testing
→ Validation
→ Commit
→ Push
→ Pull request
→ CI checks
→ Merge into main

Branch protection and automated CI checks will be introduced
after the initial repository baseline is established.

## Security Principles

- Never commit credentials, tokens or private keys.
- Keep Python virtual environments outside version control.
- Use least-privilege access.
- Validate scripts against simulated data before live systems.
- Prefer read-only infrastructure operations during learning.
- Require human approval for sensitive automation actions.
- Maintain sanitized public documentation.
- Review staged changes before every commit.

## Documentation

- [ELI10 Learning Documentation](docs/eli10/README.md)
- [Phase 0 – Environment Setup](docs/eli10/00-environment-setup.md)
- [Phase 1 – Python Fundamentals](docs/eli10/01-python-fundamentals.md)
- [Learning Progress Tracker](docs/learning-progress.md)
- [Incident Register](docs/incident-register.md)

## Learning Resources

- Automate the Boring Stuff with Python
- Official Python documentation
- Harvard CS50P
- Practical infrastructure engineering exercises

## Long-Term Goal

Develop the ability to independently design, build, test,
troubleshoot and maintain Python-based infrastructure
automation, API services and AI-powered operational tools.

## Author

Adeola Alabi

Linux Infrastructure | DevOps | Kubernetes | Python | AI Engineering

## Project Status

Active learning and development.

Project documentation and practical deliverables will evolve
as each learning phase is completed.
