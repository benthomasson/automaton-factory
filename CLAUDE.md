# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Automaton Factory** is a system for automatically creating Automatons through an iterative AI-driven loop. The project uses multiple specialized AI agents working in coordination to build, test, and refine automatons.

### What are Automatons?

Automatons are a generalization over Python programs, Ansible, and Terraform, focused on the DevOps domain. They are self-contained containers that perform DevOps actions to build, maintain, and repair infrastructure state automatically.

Key characteristics:
- Self-contained containerized units
- DevOps-focused (infrastructure provisioning, configuration management, state repair)
- Abstract over multiple infrastructure-as-code paradigms (imperative Python, declarative Ansible/Terraform)
- Autonomous operation for infrastructure lifecycle management

## Architecture

The system operates through a 4-stage iterative loop, with each stage powered by its own AI agent:

1. **Build Stage**: Agent responsible for constructing the automaton code/logic (Python/Ansible/Terraform)
2. **Environment Simulation Stage**: Agent that simulates the runtime environment and infrastructure context for the automaton
3. **Test Stage**: Agent that executes tests against the automaton to validate DevOps behavior and infrastructure state changes
4. **Review Stage**: Agent that analyzes results and determines if further iterations are needed

Each iteration through this loop refines the automaton based on feedback from testing and review, creating a continuous improvement cycle until the automaton correctly manages the target infrastructure state.

## Current State

The repository is in initial setup phase. As the project develops, this file should be updated with:
- Commands for running each stage of the loop
- How to configure and orchestrate the 4 AI agents
- Container runtime and build specifications
- Testing strategies for infrastructure state validation
- Implementation details of the iterative improvement mechanism
- Integration with Python/Ansible/Terraform toolchains

## Repository Context

- **Platform**: macOS (Darwin)
- **Main Branch**: main
