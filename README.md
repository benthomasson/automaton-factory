# Automaton Factory

A system for automatically creating Automatons through an iterative AI-driven loop.

## What are Automatons?

Automatons are a generalization over Python programs, Ansible, and Terraform, focused on the DevOps domain. They are self-contained containers that perform DevOps actions to build, maintain, and repair infrastructure state automatically.

**Key characteristics:**
- Self-contained containerized units
- DevOps-focused (infrastructure provisioning, configuration management, state repair)
- Abstract over multiple infrastructure-as-code paradigms (imperative Python, declarative Ansible/Terraform)
- Autonomous operation for infrastructure lifecycle management

## How It Works

Automaton Factory uses multiple specialized AI agents working in coordination through a 4-stage iterative loop:

```mermaid
graph TD
    Start([Requirements]) --> Build[Build Stage<br/>Construct automaton code]
    Build --> Sim[Environment Simulation Stage<br/>Simulate infrastructure context]
    Sim --> Test[Test Stage<br/>Validate behavior & state]
    Test --> Review[Review Stage<br/>Analyze results]
    Review -->|Needs Improvement| Build
    Review -->|Complete| End([Automaton Ready])

    style Build fill:#e1f5ff
    style Sim fill:#fff4e1
    style Test fill:#ffe1f5
    style Review fill:#e1ffe1
```

1. **Build Stage**: Agent constructs the automaton code/logic (Python/Ansible/Terraform)
2. **Environment Simulation Stage**: Agent simulates the runtime environment and infrastructure context
3. **Test Stage**: Agent executes tests to validate DevOps behavior and infrastructure state changes
4. **Review Stage**: Agent analyzes results and determines if further iterations are needed

Each iteration through this loop refines the automaton based on feedback from testing and review, creating a continuous improvement cycle until the automaton correctly manages the target infrastructure state.

## Status

This project is currently in initial development phase.
