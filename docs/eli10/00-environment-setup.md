
# Phase 0 – Python Development Environment Setup

## 1. Overview

Phase 0 establishes a secure and reproducible Linux-based
Python development environment for infrastructure automation,
DevOps, Kubernetes, API development and AI engineering.

The environment provides an isolated platform for learning,
experimentation, testing and troubleshooting.

## 2. Learning Objectives

- Understand physical and virtual development environments.
- Understand hypervisors and virtual machines.
- Configure Linux networking and remote access.
- Implement secure SSH authentication.
- Understand Python virtual environments.
- Configure Git and GitHub CLI.
- Establish professional version control practices.
- Document infrastructure incidents and resolutions.

## 3. Environment Specifications

| Component | Configuration |
|---|---|
| Physical workstation | Windows 11 Pro |
| Physical memory | 16 GB |
| Hypervisor | Microsoft Hyper-V |
| Virtual machine | python-lab01 |
| Guest operating system | Rocky Linux 10.3 |
| VM generation | Generation 2 |
| Virtual processors | 2 |
| Startup memory | 3 GB |
| Minimum dynamic memory | 2 GB |
| Maximum dynamic memory | 4 GB |
| Virtual disk | 40 GB |
| Disk format | Dynamically expanding VHDX |
| Firmware | UEFI |
| Secure Boot | Enabled |
| Linux username | mino |
| Python version | 3.12.16 |
| Git version | 2.52.1 |
| GitHub CLI version | 2.108.0 |
| Text editor | Vim |
| Remote access | MobaXterm over SSH |

## 4. Infrastructure Architecture

    Windows 11 Workstation
              |
        Microsoft Hyper-V
              |
         python-lab01
         Rocky Linux
          /        \
      NAT NIC    Management NIC
         |             |
      Internet     Windows Host
                       |
                   MobaXterm

### ELI10 Explanation

A hypervisor allows one physical computer to run multiple
virtual computers.

A virtual machine behaves like an independent computer
with its own operating system, memory, processors,
storage and network interfaces.

The Windows workstation is the physical host.
Rocky Linux is the guest operating system.

## 5. Hypervisor Selection

### Initial Approach

Oracle VirtualBox was initially selected for hosting
the Rocky Linux development environment.

However, repeated freezing prevented reliable installation
and operation.

### Investigation

The investigation identified:

- Significant physical memory pressure.
- Microsoft Hyper-V already enabled.
- Existing virtualization resources requiring review.

The exact root cause of the VirtualBox freezing was
not conclusively established.

### Resolution

Microsoft Hyper-V was selected as the alternative
virtualization platform.

An unused Ubuntu virtual machine was gracefully stopped
and removed from Hyper-V registration after its checkpoint
chain was consolidated.

Its virtual disk was retained as a precaution.

No Windows security features were disabled.

### ELI10 Explanation

Instead of repeatedly troubleshooting an unstable
virtualization platform, an existing alternative was
selected to establish a reliable development environment.

This demonstrates evidence-based infrastructure
decision-making.

## 6. Rocky Linux Installation Media

The Rocky Linux 10.3 installation ISO was downloaded
and its SHA-256 checksum was verified against the
published distribution checksum.

### Example PowerShell Command

    Get-FileHash -Path "Rocky-10.3-x86_64-dvd1.iso" -Algorithm SHA256

### Command Explanation

| Component | Purpose |
|---|---|
| Get-FileHash | Calculates a file checksum |
| -Path | Identifies the file to examine |
| -Algorithm | Selects the hashing algorithm |
| SHA256 | Uses a 256-bit cryptographic hash |

### ELI10 Explanation

A checksum is similar to a digital fingerprint.

If the downloaded file has the same checksum as the
published reference, this provides evidence that the
file matches the expected download.

Checksum verification was completed successfully.

Independent cryptographic signature verification was
not performed.

## 7. Virtual Machine Provisioning

A Generation 2 Hyper-V virtual machine was provisioned
with the following configuration:

- Two virtual processors.
- Dynamically expanding 40 GB virtual disk.
- Dynamic memory enabled.
- UEFI firmware.
- Secure Boot enabled.
- Two virtual network interfaces.
- Automatic checkpoints disabled.

The Rocky Linux minimal installation profile was selected
to reduce unnecessary software and resource consumption.

The standard administrative Linux account is mino.

## 8. Network Architecture

The virtual machine uses two network interfaces.

| Interface | Network Type | Purpose |
|---|---|---|
| eth0 | NAT | Internet access |
| eth1 | Internal network | Host-to-guest management |

The NAT interface obtains its network configuration
through DHCP.

The management interface uses a static private IPv4
address without an additional default gateway.

### ELI10 Explanation

The NAT interface allows the virtual machine to access
external services such as package repositories and GitHub.

The internal interface provides a dedicated connection
between the Windows workstation and the Linux VM.

This separates management connectivity from the
internet-facing default route.

### Network Validation

HOST: python-lab01

PURPOSE: Inspect network configuration.

SAFETY: Read-only.

    ip -br address
    ip route show
    ip route show default

| Command | Explanation |
|---|---|
| ip | Linux network management utility |
| -br | Displays information in brief format |
| address | Displays network interface addresses |
| route show | Displays the routing table |
| default | Selects the default route |

Validation confirmed that both interfaces were operational
and the NAT interface provided the default route.

## 9. Virtual Machine Memory Optimization

### Incident

The Linux guest initially reported significantly less
usable memory than expected.

Hyper-V had reduced its assigned memory to the configured
minimum while the Linux kernel and KDUMP reserved memory
for system operations.

### Diagnostic Commands

HOST: python-lab01

SAFETY: Read-only.

    free -h
    vmstat 1 5
    grep MemTotal /proc/meminfo
    systemctl is-active kdump

| Command | Explanation |
|---|---|
| free | Displays memory utilization |
| -h | Uses human-readable units |
| vmstat | Displays system performance statistics |
| 1 5 | Samples every second, five times |
| grep | Searches for matching text |
| MemTotal | Identifies total usable Linux memory |
| systemctl is-active | Checks whether a service is active |

### Resolution

The Hyper-V minimum dynamic memory allocation was
increased from 1 GB to 2 GB.

Subsequent validation confirmed improved available memory,
no active swap utilization at the time of testing,
working SSH connectivity and an operational KDUMP service.

The remaining difference between assigned and usable
memory was not fully attributed.

## 10. Linux Security Baseline

The following security controls were retained:

| Security Control | Status |
|---|---|
| SELinux | Enforcing |
| firewalld | Active |
| SSH service | Active and enabled |
| Secure Boot | Enabled |
| KDUMP | Active |

### Validation Commands

    getenforce
    systemctl is-active firewalld
    systemctl is-active sshd
    systemctl is-enabled sshd
    systemctl is-active kdump

### ELI10 Explanation

SELinux controls what applications are permitted to do.

The firewall controls network traffic.

SSH provides encrypted remote access.

Secure Boot helps protect the operating system boot
process against unauthorized boot components.

KDUMP supports kernel crash investigation.

These controls were not disabled to simplify installation.

## 11. SSH Public Key Authentication

A dedicated ED25519 SSH key pair was generated on the
Windows workstation.

The private key remains on the Windows workstation.

Only the public key was transferred to the Linux VM.

### Example PowerShell Command

    ssh-keygen -t ed25519 -a 100 -C "python-lab-access"

| Flag | Explanation |
|---|---|
| -t ed25519 | Selects the ED25519 key algorithm |
| -a 100 | Sets key derivation rounds for private key protection |
| -C | Adds an identifying comment |

### Linux Authorized Keys

The public key is stored in:

    ~/.ssh/authorized_keys

The SSH directory uses permission mode 700.

The authorized_keys file uses permission mode 600.

### Permission Explanation

| Permission | Meaning |
|---|---|
| 700 | Owner can read, write and access the directory |
| 600 | Owner can read and write the file |

### ELI10 Explanation

The public key is comparable to a lock.

The private key is comparable to the matching key.

The private key must remain protected and must never
be uploaded to a public Git repository.

### Validation

Successful SSH public key authentication was confirmed
through fresh MobaXterm connections and SSH service logs.

## 12. SSH Service Hardening

Change reference: PYLAB-CHG-001

A dedicated SSH configuration drop-in was created:

    /etc/ssh/sshd_config.d/00-python-lab-hardening.conf

Configuration:

    PubkeyAuthentication yes
    PasswordAuthentication no
    PermitRootLogin no
    KbdInteractiveAuthentication no
    PermitEmptyPasswords no
    X11Forwarding no
    AuthenticationMethods publickey

### Configuration Explanation

| Directive | Purpose |
|---|---|
| PubkeyAuthentication | Enables public key authentication |
| PasswordAuthentication | Disables SSH password authentication |
| PermitRootLogin | Prevents direct root SSH login |
| KbdInteractiveAuthentication | Disables keyboard-interactive authentication |
| PermitEmptyPasswords | Rejects empty-password authentication |
| X11Forwarding | Disables unnecessary graphical forwarding |
| AuthenticationMethods | Requires public key authentication |

### Validation Commands

    sudo sshd -t
    sudo sshd -T
    sudo systemctl reload sshd
    systemctl is-active sshd

| Command | Explanation |
|---|---|
| sudo | Executes an authorized privileged command |
| sshd -t | Validates SSH configuration syntax |
| sshd -T | Displays effective SSH configuration |
| systemctl reload | Reloads service configuration |

Hyper-V console access was checked before applying
the SSH hardening configuration.

A fresh SSH connection confirmed successful key-based
authentication after the configuration was applied.

An independent forced-password rejection test was
not performed.

### Recovery Strategy

If SSH access becomes unavailable, use the Hyper-V
console to access the VM locally.

Inspect or disable the custom SSH configuration,
validate the remaining configuration and reload SSH.

Do not disable security controls without authorization.

## 13. Operating System Updates

HOST: python-lab01

PURPOSE: Install available Rocky Linux updates.

SAFETY: Modifies installed operating system packages.

    sudo dnf upgrade --refresh

| Command | Explanation |
|---|---|
| dnf | Rocky Linux package management utility |
| upgrade | Installs available package updates |
| --refresh | Refreshes repository metadata |

The update completed successfully.

The virtual machine was rebooted and the updated
kernel was verified.

### Validation

    uname -r
    cat /etc/os-release

## 14. Python Installation Validation

Python 3.12.16 was available on the Linux system.

    python3 --version

### ELI10 Explanation

Python is the programming language used to write
our automation tools.

The Python interpreter reads and executes Python code.

The interpreter installed by the operating system
must not be modified unnecessarily.

## 15. Python Virtual Environment

The project uses an isolated Python virtual environment.

### Project Creation

    mkdir -p ~/projects/python-infrastructure-automation-lab

    cd ~/projects/python-infrastructure-automation-lab

    python3 -m venv .venv

    source .venv/bin/activate

### Command Explanation

| Command | Explanation |
|---|---|
| mkdir -p | Creates the project directory |
| cd | Changes the current working directory |
| python3 | Runs the Python interpreter |
| -m | Executes a Python module |
| venv | Python virtual environment module |
| .venv | Virtual environment directory name |
| source | Executes a shell script in the current shell |
| activate | Configures the shell to use the environment |

### ELI10 Explanation

A virtual environment is a separate Python workspace.

It allows different projects to install their own
dependencies without interfering with one another
or with the operating system's Python installation.

### Validation

    which python
    python --version
    python -m pip --version
    echo "$VIRTUAL_ENV"

### Deactivation

    deactivate

This returns the shell to its normal Python environment.

## 16. Bash Project Alias

A project alias was added to the user's Bash configuration.

File:

    ~/.bashrc

Configuration:

    alias pylab='cd ~/projects/python-infrastructure-automation-lab && source .venv/bin/activate'

Apply the configuration:

    source ~/.bashrc

Start the development environment:

    pylab

### ELI10 Explanation

An alias is a shortcut for a longer command.

The pylab alias changes into the project directory
and activates the Python virtual environment.

The && operator executes the second command only
when the first command succeeds.

## 17. Git Configuration

Git was installed and configured for local version control.

### Installation

    sudo dnf install git

### Configuration Example

    git config --global user.name "Your Name"
    git config --global user.email "YOUR_VERIFIED_EMAIL"
    git config --global init.defaultBranch main
    git config --global core.editor vim

### Validation

    git --version
    git config --global --get user.name
    git config --global --get init.defaultBranch
    git config --global --get core.editor

### ELI10 Explanation

Git records changes to project files.

A commit is a saved version of selected project changes.

GitHub provides remote repository hosting and
collaboration services.

Git commit identity is separate from GitHub authentication.

Personal email addresses are omitted from this
public documentation.

## 18. GitHub CLI Installation

GitHub CLI was installed using the official GitHub
CLI RPM repository.

    sudo dnf install 'dnf-command(config-manager)'

    sudo dnf config-manager --add-repo https://cli.github.com/packages/rpm/gh-cli.repo

    sudo dnf --setopt=gh-cli.gpgcheck=1 install gh

### Validation

    gh --version
    command -v gh
    rpm -q gh

### Command Explanation

| Component | Purpose |
|---|---|
| config-manager | Manages DNF repository configuration |
| --add-repo | Adds a package repository |
| --setopt | Overrides a DNF configuration option |
| gpgcheck=1 | Enables package signature checking |
| command -v | Identifies the executable location |
| rpm -q | Queries installed RPM package information |

Package installation completed successfully with
signature checking enabled.

Independent verification of the newly imported signing
key fingerprint was not performed.

## 19. GitHub Authentication

GitHub CLI authentication was configured using HTTPS
and browser-based device authorization.

    gh auth login

    gh auth status

    gh auth setup-git

### ELI10 Explanation

GitHub CLI requires authentication to perform
authorized operations on a GitHub account.

An access token provides temporary authorization.

A refresh token allows GitHub CLI to obtain a new
access token when required.

The Git credential helper allows Git to obtain
credentials managed by GitHub CLI.

### Troubleshooting

Initial authentication attempts failed with connectivity
and authentication request errors.

Internet connectivity, DNS resolution, HTTPS access,
GitHub API access and system clock synchronization
were subsequently validated.

Authentication eventually succeeded using an expiring
token with automatic refresh.

The original failure's exact root cause remains
unconfirmed.

### Credential Security Validation

    stat -c '%a %U:%G %n' ~/.config/gh/hosts.yml

    git config --global --get-all credential.https://github.com.helper

    gh api user --jq '.login'

    gh repo list --limit 5

Validation confirmed:

- Credential configuration permissions of 600.
- Correct Linux user ownership.
- GitHub CLI credential helper configured.
- Successful authenticated API access.
- Successful repository listing.

Credential files and authentication tokens must
never be published.

## 20. Local Git Repository Initialization

    git init -b main

### Validation

    git rev-parse --show-toplevel
    git branch --show-current
    git status -sb

### ELI10 Explanation

The git init command creates the hidden .git directory.

This directory contains Git's internal configuration,
repository objects, references and commit history.

The main branch was selected as the initial branch.

## 21. GitHub Repository Creation

The remote repository was initially created as private.

    gh repo create python-infrastructure-automation-lab \
        --private \
        --source=. \
        --remote=origin

The repository was subsequently changed to public
with explicit approval.

    gh repo edit brunobrunt/python-infrastructure-automation-lab \
        --visibility public \
        --accept-visibility-change-consequences

### Validation

    git remote -v

    gh repo view --json nameWithOwner,visibility,url

Public visibility was confirmed before uploading
any project files.

## 22. Gitignore Configuration

A .gitignore file was created to exclude:

- Python virtual environments.
- Python cache files.
- Environment configuration files.
- Credentials and private keys.
- Temporary files and logs.
- IDE configuration files.
- Python build artifacts.

### Validation

    git check-ignore -v .venv/bin/python

    git check-ignore -v .env .env.production secrets/test.txt

    git status --short --ignored

### ELI10 Explanation

Gitignore tells Git which untracked files and
directories should be excluded from version control.

It does not remove files already tracked by Git.

It is not a replacement for security reviews.

## 23. Documentation Structure

    docs/
    ├── eli10/
    │   ├── README.md
    │   ├── 00-environment-setup.md
    │   └── 01-python-fundamentals.md
    ├── incident-register.md
    └── learning-progress.md

Supporting project directories:

    exercises/
    projects/
    scripts/
    tests/

Git does not track empty directories.

These directories will appear in the remote repository
when tracked files are added.

## 24. Incident Management

Significant infrastructure incidents are recorded
in the project incident register.

See:

[Incident Register](../incident-register.md)

Incident documentation should include:

- Incident identifier.
- Problem description.
- Impact.
- Investigation.
- Root cause or suspected cause.
- Resolution.
- Validation.
- Current status.

Unconfirmed root causes must not be presented as facts.

## 25. Phase 0 Completion Checklist

- [x] Assess Windows development workstation.
- [x] Select virtualization platform.
- [x] Verify Rocky Linux installation ISO checksum.
- [x] Provision Hyper-V virtual machine.
- [x] Install Rocky Linux.
- [x] Configure virtual networking.
- [x] Validate internet connectivity.
- [x] Optimize dynamic memory allocation.
- [x] Validate Linux security controls.
- [x] Configure SSH public key authentication.
- [x] Apply SSH hardening.
- [x] Update Rocky Linux.
- [x] Validate Python installation.
- [x] Create Python virtual environment.
- [x] Configure Bash project alias.
- [x] Install and configure Git.
- [x] Install GitHub CLI.
- [x] Authenticate with GitHub.
- [x] Validate repository access.
- [x] Initialize local Git repository.
- [x] Create public GitHub repository.
- [x] Configure and validate gitignore.
- [x] Create initial documentation structure.
- [x] Populate professional project README.
- [x] Populate ELI10 documentation index.
- [ ] Validate Phase 0 documentation.
- [ ] Complete incident register.
- [ ] Complete learning progress tracker.
- [ ] Review public commit identity and staged files.
- [ ] Create initial Git commit.
- [ ] Push initial repository baseline.
- [ ] Complete Phase 0 closure assessment.
- [ ] Produce Phase 0 printable PDF reference.

## 26. Key Takeaways

- Reliable infrastructure supports effective learning.
- Troubleshooting should be evidence-driven.
- Security controls should not be disabled for convenience.
- Python dependencies should be isolated.
- Version control should begin early in a project.
- Authentication credentials must remain protected.
- Documentation is part of engineering, not an afterthought.
- Successful validation is more important than assumptions.

## 27. Phase 0 Status

Infrastructure environment: Operational.

Repository documentation: In progress.

Initial repository baseline: Pending.

Phase 0 closure: Pending.

Last updated: 2026-12-31
