# Hermes + Eliza OS Web3 Skill

A defensive security skill for a Hermes master agent that orchestrates Eliza OS sub-agents for authorized Web3, DeFi, smart-contract, and prompt-injection bug hunting.

## What this skill covers

- Hermes master-agent orchestration
- Eliza OS sub-agent role templates
- Web3 and DeFi vulnerability discovery workflow
- Smart-contract audit heuristics
- Prompt-injection and agent-security testing with benign canaries
- Evidence ledger and report templates
- Safety rules for scoped, authorized testing only

## Usage

Load [`SKILL.md`](./SKILL.md) into your agent skill directory or agent runtime.

Recommended flow:

1. Confirm target scope and authorization.
2. Let Hermes create the task graph.
3. Assign Eliza OS sub-agents to recon, contract sweep, DeFi invariant review, prompt-injection testing, PoC validation, and triage.
4. Keep all evidence in the Hermes evidence ledger.
5. Submit only validated findings with safe reproduction steps and remediation.

## Safety

This skill is for defensive work only: bug bounty programs, internal audits, CTFs, local forks, and sandbox testing. Do not use it to steal funds, harvest secrets, access systems without authorization, or run production automation that violates a program's rules.
