
# Python Infrastructure Automation Lab – Incident Register

## 1. Purpose

This document maintains a record of significant technical
incidents encountered throughout the development of the
Python Infrastructure Automation Lab.

The objectives are to:

- Document technical problems and their impact.
- Maintain evidence-based troubleshooting records.
- Identify confirmed and suspected root causes.
- Record corrective actions and validation results.
- Prevent recurrence where possible.
- Develop independent troubleshooting skills.
- Demonstrate professional incident management practices.

This register is maintained as living documentation.

## 2. Incident Severity Classification

| Priority | Classification | Description |
|---|---|---|
| P0 | Emergency | Critical environment failure or security emergency |
| P1 | Urgent | Major disruption preventing essential operations |
| P2 | Moderate | Significant functional degradation |
| P3 | Minor | Limited disruption with manageable impact |
| P4 | Planned | Preventive maintenance or improvement |

Severity is determined by operational impact, not simply
the technical complexity of an issue.

## 3. Incident Status Definitions

| Status | Meaning |
|---|---|
| Open | Incident requires investigation |
| Investigating | Troubleshooting is in progress |
| Mitigated | Impact reduced through a workaround |
| Resolved | Operational functionality restored |
| Closed | Resolution and validation documented |
| Retired | Affected component is no longer in use |
| Validation Pending | Corrective action requires further verification |

Operational resolution does not necessarily mean that
the underlying root cause has been conclusively established.

## 4. Incident Summary

| Incident ID | Description | Priority | Status |
|---|---|---|---|
| PYLAB-INC-001 | Incorrect ISO attachment | P3 | Resolved |
| PYLAB-INC-002 | ISO checksum parsing issue | P3 | Resolved |
| PYLAB-INC-003 | VirtualBox freezing | P2 | Mitigated |
| PYLAB-INC-004 | Excessive Ubuntu dynamic memory ceiling | P3 | Retired |
| PYLAB-INC-005 | Long-lived Hyper-V checkpoint | P3 | Resolved |
| PYLAB-INC-006 | Ubuntu guest IP reporting issue | P3 | Retired |
| PYLAB-INC-007 | Git and GitHub CLI PATH issue | P3 | Resolved |
| PYLAB-INC-008 | Hyper-V management service stopped | P2 | Resolved |
| PYLAB-INC-009 | Python syntax entered in PowerShell | P3 | Validation Pending |
| PYLAB-INC-010 | Hyper-V firmware readback discrepancy | P3 | Resolved |
| PYLAB-INC-011 | Low usable Linux guest memory | P2 | Resolved |
| PYLAB-INC-012 | Invalid SSH authorized key entry | P3 | Resolved |
| PYLAB-INC-013 | Incorrect SSH configuration filename | P3 | Resolved |
| PYLAB-INC-014 | GitHub CLI authentication failure | P2 | Resolved |

Priority assignments are retrospective estimates based
on the impact within this learning environment.

## 5. Detailed Incident Records

### PYLAB-INC-001 – Incorrect ISO Attachment

Component: Oracle VirtualBox

Priority: P3

Status: Resolved

Problem:

The Rocky Linux installation ISO was incorrectly attached
as a virtual hard disk instead of optical installation media.

Impact:

VirtualBox returned an attachment error, preventing
the intended installation workflow.

Root cause:

Incorrect virtual storage attachment type.

Resolution:

Attach the installation ISO to the virtual optical drive.

Validation:

The installation media attachment was corrected.

ELI10:

An ISO is similar to an installation DVD.

A virtual hard disk is where the operating system
and its files are stored.

They serve different purposes.

Lesson learned:

Validate the storage device type before attaching
installation media.

---

### PYLAB-INC-002 – ISO Checksum Parsing Issue

Component: Windows PowerShell

Priority: P3

Status: Resolved

Problem:

The initial checksum verification process encountered
a parsing issue.

Impact:

The integrity verification workflow could not initially
produce the intended comparison.

Resolution:

Correct the checksum extraction and comparison process.

Diagnostic command:

    Get-FileHash -Path "Rocky-10.3-x86_64-dvd1.iso" -Algorithm SHA256

Validation:

The calculated SHA-256 checksum matched the published
Rocky Linux checksum.

Independent signature verification was not performed.

ELI10:

A checksum acts like a digital fingerprint for a file.

The calculated fingerprint should match the expected
fingerprint before installation media is trusted.

Lesson learned:

Validate command output and data formatting before
performing automated comparisons.

---

### PYLAB-INC-003 – VirtualBox Freezing

Component: Oracle VirtualBox

Priority: P2

Status: Mitigated through platform migration

Problem:

VirtualBox repeatedly became unresponsive during
virtual machine preparation and installation.

Impact:

The Python development environment could not be
established reliably using the original hypervisor.

Investigation:

- Reviewed physical memory utilization.
- Reviewed Windows virtualization configuration.
- Identified significant host memory pressure.
- Confirmed that Microsoft Hyper-V was enabled.

Root cause:

Not conclusively established.

Memory pressure and hypervisor interaction were
possible contributing factors.

Resolution:

Migrated the development environment to Microsoft Hyper-V.

Validation:

Rocky Linux was successfully installed and operated
under Hyper-V.

SSH connectivity and Python development tools
were subsequently validated.

Lesson learned:

A reliable alternative platform may be preferable
to prolonged troubleshooting when the original
platform is not a project requirement.

The successful workaround does not prove that
the original VirtualBox defect was repaired.

---

### PYLAB-INC-004 – Excessive Dynamic Memory Ceiling

Component: Existing Hyper-V Ubuntu virtual machine

Priority: P3

Status: Retired

Problem:

An existing Ubuntu virtual machine had an excessively
large maximum dynamic memory configuration relative
to the physical workstation's available memory.

Impact:

The configuration represented a potential resource
management concern.

Actual host memory exhaustion caused by this ceiling
was not established.

Investigation:

Reviewed virtual machine memory configuration
and physical host capacity.

Diagnostic command:

    Get-VMMemory -VMName "VM-NAME"

Resolution:

The unused Ubuntu virtual machine was retired.

The replacement Rocky Linux virtual machine was
configured with a realistic memory allocation range.

Lesson learned:

Virtual machine resource limits should reflect
physical infrastructure capacity and workload needs.

---

### PYLAB-INC-005 – Long-Lived Hyper-V Checkpoint

Component: Hyper-V virtual storage

Priority: P3

Status: Resolved

Problem:

An existing Ubuntu virtual machine had a long-lived
checkpoint requiring review before retirement.

Impact:

The checkpoint introduced additional virtual disk
dependencies.

Investigation commands:

    Get-VMSnapshot -VMName "VM-NAME"

    Get-VHD -Path "PATH-TO-VIRTUAL-DISK"

Resolution:

The checkpoint chain was consolidated before
removing the virtual machine registration.

Validation:

The remaining virtual hard disk was confirmed
to have no parent disk dependency.

The virtual disk was retained as a precaution.

ELI10:

A checkpoint preserves a virtual machine state.

Over time, checkpoint-related disk dependencies
can complicate storage management.

Lesson learned:

Review checkpoint and virtual disk dependencies
before retiring virtual infrastructure.

---

### PYLAB-INC-006 – Ubuntu Guest IP Reporting Issue

Component: Existing Hyper-V Ubuntu virtual machine

Priority: P3

Status: Retired

Problem:

The expected guest IP address was not reported
through Hyper-V management information.

Impact:

Remote connectivity assessment was less straightforward.

Diagnostic command:

    Get-VMNetworkAdapter -VMName "VM-NAME"

Root cause:

Not conclusively established.

Resolution:

The unused Ubuntu virtual machine was retired.

The replacement Rocky Linux environment was configured
with dedicated management and NAT network interfaces.

Validation:

Host-to-guest SSH connectivity was successfully
established on the replacement environment.

Lesson learned:

Missing hypervisor-reported IP information does not
necessarily mean that guest networking has failed.

Validate networking directly inside the guest.

---

### PYLAB-INC-007 – Git and GitHub CLI PATH Issue

Component: Windows development workstation

Priority: P3

Status: Resolved

Problem:

Newly installed command-line tools were not immediately
available in the existing terminal session.

Impact:

Git and GitHub CLI commands could not initially
be executed as expected.

Diagnostic commands:

    Get-Command git
    Get-Command gh

Resolution:

Opened a new terminal session to obtain the
updated environment configuration.

Validation:

    git --version
    gh --version

Both commands executed successfully.

ELI10:

PATH tells the operating system where to search
for executable programs.

An existing terminal session may not automatically
receive changes made during software installation.

Lesson learned:

Validate executable discovery before reinstalling
software that has already been installed.

---

### PYLAB-INC-008 – Hyper-V Management Service Stopped

Component: Windows Hyper-V management service

Priority: P2

Status: Resolved

Problem:

The Hyper-V Virtual Machine Management service
was not running.

Impact:

Hyper-V management operations were disrupted.

Diagnostic command:

    Get-Service vmms

Corrective command:

    Start-Service vmms

Validation:

Hyper-V management functionality was restored.

Root cause:

The original reason for the stopped service
was not conclusively established.

ELI10:

A service is a background program that provides
functionality to other applications.

The Hyper-V management service helps manage
virtual machines.

Lesson learned:

Check required service states before investigating
higher-level application failures.

---

### PYLAB-INC-009 – Python Syntax Entered in PowerShell

Component: Windows command-line environment

Priority: P3

Status: Validation Pending

Problem:

Python instructions were entered directly into
a PowerShell session.

Impact:

The shell could not interpret the Python syntax
as intended.

Root cause:

Confusion between the PowerShell command interpreter
and the Python interpreter.

Resolution guidance:

Start the Python interpreter before entering
interactive Python instructions.

    python

Alternatively, execute a Python source file.

    python script_name.py

Validation:

The corrective procedure was explained.

Independent confirmation of the original exercise
being repeated successfully remains pending.

ELI10:

PowerShell and Python are different languages.

Instructions written for one interpreter are not
automatically understood by the other.

Lesson learned:

Identify the active interpreter before executing code.

---

### PYLAB-INC-010 – Hyper-V Firmware Readback Discrepancy

Component: Hyper-V Generation 2 firmware

Priority: P3

Status: Resolved

Problem:

Initial firmware configuration readback did not
immediately reflect the expected Secure Boot settings.

Impact:

Additional validation was required before proceeding.

Diagnostic command:

    Get-VMFirmware -VMName "VM-NAME"

Resolution:

Repeated firmware configuration validation.

Validation:

Secure Boot was subsequently confirmed as enabled
with the intended UEFI certificate authority template.

Root cause:

The original readback discrepancy was not
conclusively established.

Lesson learned:

Verify effective configuration rather than assuming
that a configuration command succeeded or failed.

---

### PYLAB-INC-011 – Low Usable Linux Guest Memory

Component: Hyper-V dynamic memory and Rocky Linux

Priority: P2

Status: Resolved

Problem:

The Rocky Linux guest initially reported significantly
less usable memory than expected.

Initial observations:

- Hyper-V assigned approximately 1 GB of memory.
- Linux reported approximately 597 MiB of usable memory.
- KDUMP reserved 256 MiB of memory.
- Available guest memory was limited.

Diagnostic commands:

    free -h
    vmstat 1 5
    grep MemTotal /proc/meminfo
    systemctl is-active kdump

Root cause:

The low minimum dynamic memory allocation and
reserved guest memory contributed to the condition.

The complete difference between assigned and usable
memory was not independently attributed.

Resolution:

Increased the minimum Hyper-V dynamic memory
allocation from 1 GB to 2 GB.

Retained the KDUMP crash recovery service.

Validation:

- Hyper-V assigned 2 GB of memory.
- Linux reported approximately 1.6 GiB of usable memory.
- Approximately 1.2 GiB was available.
- No swap utilization was observed during validation.
- SSH connectivity remained operational.
- KDUMP remained active.

ELI10:

Assigned memory is the memory provided to the VM.

Usable memory is the portion available to the Linux
operating system after relevant reservations.

Lesson learned:

Compare hypervisor allocation, guest memory usage
and reserved memory before changing system settings.

---

### PYLAB-INC-012 – Invalid SSH Authorized Key Entry

Component: OpenSSH public key authentication

Priority: P3

Status: Resolved

Problem:

The initial public key transfer produced an invalid
entry in the Linux authorized_keys file.

Impact:

The transferred key could not be validated as
a correctly formatted SSH public key.

Diagnostic commands:

    ssh-keygen -lf ~/.ssh/authorized_keys

    stat -c '%a %U:%G %n' ~/.ssh/authorized_keys

Root cause:

The initial transfer introduced an invalid key entry.

The exact text transformation responsible was
not conclusively established.

Resolution:

- Transferred the public key using MobaXterm SFTP.
- Verified the transferred public key fingerprint.
- Installed the verified public key.
- Backed up the authorized_keys file.
- Removed the invalid entry after confirming its identity.
- Restored appropriate permissions and SELinux context.

Validation:

- Exactly one valid authorized key remained.
- The public key fingerprint matched the source key.
- Fresh MobaXterm sessions authenticated successfully.
- SSH service logs confirmed public key authentication.

ELI10:

An SSH public key must retain its correct format.

Even a small unintended text modification can
make the key unusable.

Lesson learned:

Validate public key fingerprints and file formatting
before relying on newly transferred authentication keys.

---

### PYLAB-INC-013 – Incorrect SSH Configuration Filename

Component: OpenSSH configuration management

Priority: P3

Status: Resolved

Related change: PYLAB-CHG-001

Problem:

The custom SSH hardening configuration was initially
saved with an unintended filename ending.

Incorrect filename:

    00-python-lab-hardening.conf~

Expected filename:

    00-python-lab-hardening.conf

Impact:

The unintended filename did not match the SSH
configuration include pattern for .conf files.

Root cause:

Incorrect configuration filename during editing.

Resolution:

Corrected the filename and validated file ownership,
permissions and SELinux context.

Validation commands:

    sudo sshd -t

    sudo sshd -T

    systemctl is-active sshd

Validation:

The SSH configuration passed syntax validation.

The expected hardening directives appeared in the
effective configuration.

Fresh public key authentication succeeded.

ELI10:

A configuration file can contain correct instructions
but still be ignored if its filename does not match
the application's expected configuration pattern.

Lesson learned:

Validate filenames, syntax and effective configuration
before reloading infrastructure services.

---

### PYLAB-INC-014 – GitHub CLI Authentication Failure

Component: GitHub CLI authentication

Priority: P2

Status: Resolved

Problem:

Initial GitHub CLI browser-based authentication
attempts failed.

Observed errors included:

- GitHub connectivity errors.
- Authentication request processing failures.
- Browser authorization not completing CLI authentication.

Impact:

Authenticated GitHub operations were temporarily
unavailable from the Linux development environment.

Investigation commands:

    ip route show default

    ping -c 4 1.1.1.1

    getent ahostsv4 github.com

    getent ahostsv4 api.github.com

    curl -I https://github.com

    curl -I https://api.github.com

    timedatectl status

Investigation:

- Validated the default network route.
- Validated external IP connectivity.
- Validated IPv4 DNS resolution.
- Validated HTTPS connectivity.
- Reviewed system clock synchronization.
- Repeated the GitHub authentication process.

Root cause:

Not conclusively established.

Resolution:

GitHub CLI authentication eventually succeeded
using browser-based device authorization and
an expiring access token with automatic refresh.

Validation commands:

    gh auth status

    gh auth setup-git

    gh api user --jq '.login'

    gh repo list --limit 5

Validation:

- GitHub account authentication succeeded.
- Authenticated API access succeeded.
- Repository listing succeeded.
- Git credential helper was configured.
- Credential file permissions were validated.

No authentication tokens are included in this register.

ELI10:

Successful internet connectivity does not guarantee
successful application authentication.

Networking, DNS, HTTPS and authorization are
separate components that require independent validation.

Lesson learned:

Troubleshoot authentication failures systematically
rather than immediately changing security settings.

## 6. Infrastructure Observations

Observations are recorded separately from incidents
when no operational failure has been established.

| Observation ID | Description | Status |
|---|---|---|
| PYLAB-OBS-001 | Linux memory pressure interface unavailable | Recorded |
| PYLAB-OBS-002 | Both network interfaces use the public firewall zone | Review Pending |
| PYLAB-OBS-003 | KDUMP crash capture not independently tested | Recorded |
| PYLAB-OBS-004 | Independent ISO signature verification not performed | Recorded |
| PYLAB-OBS-005 | New RPM signing key fingerprint not independently verified | Recorded |
| PYLAB-OBS-006 | Forced SSH password rejection test not performed | Review Pending |

These observations do not automatically represent
active infrastructure failures.

## 7. Change Management Register

| Change ID | Description | Status |
|---|---|---|
| PYLAB-CHG-001 | SSH public key authentication hardening | Implemented and validated |

### PYLAB-CHG-001 – SSH Hardening

Objectives:

- Require SSH public key authentication.
- Disable SSH password authentication.
- Disable direct root SSH login.
- Disable keyboard-interactive authentication.
- Disable unnecessary X11 forwarding.

Safety measures:

- Confirmed Hyper-V console recovery access.
- Validated SSH configuration syntax.
- Reviewed effective SSH configuration.
- Retained an existing SSH session during changes.
- Reloaded SSH rather than unnecessarily restarting it.
- Confirmed fresh public key authentication.

Rollback strategy:

Use the Hyper-V console to inspect or disable
the custom configuration drop-in.

Validate the remaining SSH configuration before
reloading the service.

## 8. Standard Troubleshooting Methodology

1. Identify the problem.
2. Determine the operational impact.
3. Collect evidence.
4. Establish the current system state.
5. Identify possible causes.
6. Test hypotheses.
7. Implement the least disruptive corrective action.
8. Validate the result.
9. Document the incident.
10. Identify preventive improvements.

Avoid changing multiple unrelated settings
simultaneously.

## 9. Incident Documentation Template

### Incident ID

PYLAB-INC-XXX

### Incident Title

Short description of the technical problem.

### Classification

- Component:
- Priority:
- Status:
- Date detected:
- Date resolved:

### Problem

Describe the observed failure.

### Impact

Describe the operational consequences.

### Investigation

Record diagnostic commands and relevant findings.

### Root Cause

Identify the confirmed cause or explicitly state
that the cause remains unconfirmed.

### Resolution

Describe the corrective action.

### Validation

Record evidence that functionality was restored.

### Prevention

Identify measures that may reduce recurrence.

### ELI10 Explanation

Explain the technical problem in simple language.

### Lessons Learned

Summarize the knowledge gained.

## 10. Incident Management Principles

- Troubleshoot using evidence.
- Distinguish symptoms from root causes.
- Do not invent unsupported explanations.
- Prefer read-only diagnostics initially.
- Preserve security controls.
- Obtain approval for sensitive changes.
- Validate corrective actions.
- Protect confidential infrastructure information.
- Record unresolved observations.
- Treat troubleshooting as a learning opportunity.

## 11. Supporting Documentation

- [Project README](../README.md)
- [ELI10 Documentation Index](eli10/README.md)
- [Phase 0 Environment Setup](eli10/00-environment-setup.md)
- [Learning Progress Tracker](learning-progress.md)

Last updated: 2027-01-01
