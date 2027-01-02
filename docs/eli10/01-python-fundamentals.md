
# Phase 1 – Python Fundamentals

## 1. Overview

Phase 1 introduces the fundamental concepts of Python
programming through practical infrastructure automation
examples.

The objective is to develop independent programming skills
rather than simply copying and executing existing code.

No previous advanced Python programming experience is assumed.

## 2. Prerequisites

- Operational Rocky Linux development environment.
- Python 3.12 installed and validated.
- Python virtual environment configured.
- Git and GitHub CLI configured.
- Basic Linux command-line knowledge.
- Phase 0 environment setup completed.

## 3. Learning Objectives

By the end of this phase, the learner should be able to:

- Understand how Python executes programs.
- Create and execute Python scripts.
- Understand variables and data types.
- Perform arithmetic and comparison operations.
- Accept input and display output.
- Implement conditional logic.
- Use loops to automate repetitive tasks.
- Work with Python collections.
- Create reusable functions.
- Identify and troubleshoot common Python errors.
- Explain Python code independently.
- Build a basic server health checker.

## 4. Learning Roadmap

| Lesson | Topic | Infrastructure Application | Status |
|---|---|---|---|
| 1.1 | Python interpreter and scripts | Execute automation scripts | Planned |
| 1.2 | Variables | Store server information | Introduced |
| 1.3 | Data types | Represent infrastructure metrics | Introduced |
| 1.4 | Arithmetic operators | Calculate resource utilization | Planned |
| 1.5 | Strings | Process hostnames and messages | Planned |
| 1.6 | Input and output | Accept and display server information | Planned |
| 1.7 | Comparison operators | Compare resource thresholds | Planned |
| 1.8 | Boolean logic | Determine system health | Planned |
| 1.9 | Conditional statements | Generate health warnings | Planned |
| 1.10 | Lists | Manage multiple servers | Planned |
| 1.11 | Dictionaries | Represent server configurations | Introduced |
| 1.12 | Tuples and sets | Manage structured and unique values | Planned |
| 1.13 | Loops | Perform repetitive infrastructure checks | Planned |
| 1.14 | Functions | Build reusable health-check logic | Planned |
| 1.15 | Error handling | Handle unexpected failures | Planned |
| 1.16 | Testing and debugging | Validate automation behavior | Planned |
| 1.17 | Practical project | Basic server health checker | Planned |
| 1.18 | Phase assessment | Demonstrate independent understanding | Planned |

Introduced means the concept has been encountered during
preliminary discussions but has not been formally mastered.

## 5. Learning Methodology

Each lesson follows the established learning cycle:

Learn
→ Understand
→ Write
→ Test
→ Debug
→ Explain
→ Document
→ Repeat

Only one major new concept will be introduced at a time.

Practical exercises should be attempted independently
before reviewing complete solutions.

## 6. Python and Bash

Existing Linux and Bash knowledge will be used to
introduce equivalent Python concepts where appropriate.

| Bash Concept | Python Equivalent |
|---|---|
| Shell variables | Python variables |
| echo | print() |
| Shell arithmetic | Arithmetic expressions |
| if statements | Conditional statements |
| for loops | for loops |
| while loops | while loops |
| Shell functions | Python functions |
| Command exit status | Process return codes |

These comparisons are introductory.

Python and Bash have different syntax, execution models
and data-handling capabilities.

## 7. Development Workflow

Start the project environment:

    pylab

Validate the Python interpreter:

    python --version
    which python

Create or edit Python scripts using Vim.

Execute a Python script:

    python script_name.py

Deactivate the virtual environment when necessary:

    deactivate

All practical scripts will be tested before committing
them to the project repository.

## 8. Phase 1 Practical Project

Project name: Basic Server Health Checker

The project will progressively combine the Python
fundamentals introduced throughout this phase.

### Planned Capabilities

- Store server identification information.
- Represent CPU, memory and disk utilization.
- Calculate available system resources.
- Compare resource utilization against thresholds.
- Classify system health.
- Display structured health-check results.
- Handle invalid input.
- Organize reusable logic into functions.

### Safety

Initial development will use simulated infrastructure data.

No production systems will be modified.

Real system integration will be introduced after the
fundamental programming concepts are understood.

## 9. Learning Resources

Primary and supplementary learning resources:

- Automate the Boring Stuff with Python.
- Official Python documentation.
- Harvard CS50P.
- Relevant Python programming tutorials.
- Practical infrastructure automation exercises.

Textbook chapter and page references will be added
after confirming the edition being used.

## 10. Assessment Framework

| Category | Maximum Score |
|---|---:|
| Conceptual understanding | 25 |
| Problem-solving logic | 25 |
| Code correctness | 20 |
| Debugging and testing | 15 |
| Technical articulation | 15 |
| Total | 100 |

Target score: 80% or higher.

Assessment results will be recorded in the learning
progress tracker.

## 11. Phase 1 Completion Criteria

- [ ] Understand Python variables and data types.
- [ ] Understand arithmetic and comparison operators.
- [ ] Understand strings and collections.
- [ ] Implement conditional logic.
- [ ] Implement loops independently.
- [ ] Create reusable Python functions.
- [ ] Understand basic error handling.
- [ ] Test and troubleshoot Python scripts.
- [ ] Complete the basic server health checker.
- [ ] Explain the completed project independently.
- [ ] Complete the Phase 1 assessment.
- [ ] Update living technical documentation.
- [ ] Produce the Phase 1 printable PDF reference.

## 12. Phase Status

Status: Pending formal commencement.

Preliminary concepts have been introduced.

Formal lessons will begin after Phase 0 closure.

## 13. Supporting Documentation

- [Project README](../../README.md)
- [ELI10 Documentation Index](README.md)
- [Phase 0 Environment Setup](00-environment-setup.md)
- [Learning Progress Tracker](../learning-progress.md)
- [Incident Register](../incident-register.md)

Last updated: 2027-01-01
