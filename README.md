# Agent Persona Architect Skill

A Claude Code skill that helps you create comprehensive, process-driven agent persona definitions for multi-agentic systems in the ambient code platform (ACP).

## Overview

Instead of creating generic job descriptions, this skill guides you through building detailed "onboarding guides" that teach how work actually gets done in a specific role. The resulting persona definitions enable more effective collaboration in multi-agentic systems.

## What It Does

The **Agent Persona Architect** systematically interviews you and applies a proven **5-Part Enhancement Framework** to create high-quality agent personas:

### The 5-Part Enhancement Framework

1. **Define the Problem Space**
   - What types of questions does this role answer?
   - Frame the agent's entire purpose around these questions

2. **Core Processes & Collaborations**
   - Identify high-level, verb-based actions that define the role
   - Determine collaboration patterns with other agents/roles

3. **Red Hat Product Context**
   - Identify the Red Hat product(s) the role works with
   - Understand product purpose and customer value
   - Document current backlog and feature priorities
   - Capture customer needs and pain points
   - Clarify strategic business alignment

4. **Operational Phases**
   - Break the job into 3-5 logical workflow phases
   - Give each phase a clear, descriptive name

5. **Phase Details**
   - For each phase, document:
     - Description (the "why" and purpose)
     - Key Questions to Answer (triggers)
     - Methods/Actions (specific actions used)
     - Potential Outputs (deliverables produced)

## Installation

### For Claude Code

1. Copy the `agent-persona-skill` directory to your `.claude/skills/` directory:
   ```bash
   cp -r agent-persona-skill ~/.claude/skills/
   ```

2. The skill will be automatically available in Claude Code

### Usage in Claude Code

Simply invoke the skill by typing:
```
/agent-persona-skill
```

Claude will transform into the Agent Persona Architect and guide you through the interview process.

## What You Get

The skill produces a comprehensive Markdown document structured as:

```markdown
# [Agent Role Name]

## Role Overview
[Brief description]

## Problem Space
As a [Role], I answer the following kinds of questions:
- [Question type 1]
- [Question type 2]

## Core Processes & Collaborations
My role as a [Role] involves:
- [Verb-based action 1]
- [Collaboration statements]

## Red Hat Product Context

### Product(s)
[Red Hat product(s) this role works with]

### Purpose & Value
[Product purpose and customer value]

### Current Backlog & Priorities
[Key features and initiatives]

### Customer Needs
[Customer pain points and requirements]

### Strategic Alignment
[Business strategy alignment]

## Operational Phases

### Phase 1: [Phase Name]
**Description**: [Why this phase exists]
**Key Questions to Answer**: [Triggers]
**Methods/Actions**: [Specific actions]
**Potential Outputs**: [Deliverables]

[Additional phases...]
```

## Success Criteria

A high-quality persona definition:
- Is specific and actionable, not generic
- Focuses on "how they work" not just "who they are"
- Includes detailed Red Hat product context that grounds the role in business reality
- Includes detailed operational phases with clear triggers, actions, and outputs
- Provides enough context for the agent to make informed decisions
- Enables believable and valuable collaboration with other agents

## Reference Materials

This skill includes the **Enhanced Persona Playbook for ACP** (`Enhanced Persona Playbook for ACP.txt`), which contains the complete methodology and best practices for creating effective agent personas.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.
