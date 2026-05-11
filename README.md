# PM Agent System

**The AI-powered Product Management automation system.** From ideation to launch — structured agents, skills, rules, and workflows that produce portfolio-grade PM artifacts on par with Product School alumni.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Agents](https://img.shields.io/badge/agents-6-brightgreen)
![Skills](https://img.shields.io/badge/skills-4-blue)
![Frameworks](https://img.shields.io/badge/frameworks-12%2B-orange)

---

> Inspired by [everything-claude-code](https://github.com/affaan-m/everything-claude-code) (179K+ ⭐) — adapted and specialized for **Product Management** workflows.

---

## What This Is

Not just prompts. A **complete PM operating system**: 6 specialized agents, 4 workflow skills, quality rules, and reference context that work together to automate the entire product management lifecycle.

Every output is designed to match **The Product Space / Product School alumni standards** — real problem statements, quantified impact, structured frameworks, and portfolio-ready case studies.

```
Ideation → Research → Planning → PRD → Prototype → Metrics & Launch
```

## Quick Start

### Use with AI Coding Assistants
Copy the agent/skill/rule files into your AI assistant's configuration:

```bash
# Clone
git clone https://github.com/Arpit019/pm-agent-system.git
cd pm-agent-system

# For Antigravity / Gemini
cp -r agents/ ~/.agent/agents/
cp -r skills/ ~/.agent/skills/
cp -r rules/ ~/.agent/rules/

# For Claude Code
cp -r agents/ ~/.claude/agents/
cp -r skills/ ~/.claude/skills/

# For Cursor
cp -r agents/ .cursor/agents/
cp -r skills/ .cursor/skills/
```

### Use as Reference
Read the agent definitions and use the frameworks directly in your PM work:
- VFD Scoring for ideation
- RICE/MoSCoW for prioritization
- Comprehensive PRD templates
- Competitive analysis frameworks
- OKR and North Star metric templates

---

## Architecture

```
pm-agent-system/
│
├── agents/                    # 6 specialized PM agents
│   ├── pm-ideation-agent.md       # Problem framing, VFD scoring, idea canvases
│   ├── pm-planner-agent.md        # Roadmaps, RICE scoring, sprint planning
│   ├── pm-prd-writer-agent.md     # PRDs, user stories, acceptance criteria
│   ├── pm-researcher-agent.md     # TAM/SAM/SOM, competitive analysis
│   ├── pm-prototype-agent.md      # Wireframes, HTML prototypes, user flows
│   └── pm-metrics-agent.md        # North Star metrics, OKRs, funnels
│
├── skills/                    # 4 workflow definitions
│   ├── product-lifecycle.md       # End-to-end lifecycle with stage gates
│   ├── prd-template.md            # PRD template system (feature/platform/integration)
│   ├── competitive-analysis.md    # Structured competitive analysis workflow
│   └── sprint-planning.md         # Sprint planning with capacity formulas
│
├── rules/                     # Quality enforcement
│   └── pm-standards.md            # Writing standards, evidence rules, banned phrases
│
├── context/                   # Reference context
│   └── product-space-standards.md # Product Space portfolio & proof-of-work benchmarks
│
├── templates/                 # Ready-to-use templates
│   └── (PRD, research, OKR templates)
│
├── examples/                  # Worked examples
│   └── (Sample PRDs, case studies)
│
└── README.md
```

---

## Agents

### 1. PM Ideation Agent (`pm-ideation-agent.md`)
**When to use**: Brainstorming, opportunity sizing, problem framing

| Framework | Purpose |
|-----------|---------|
| VFD Scoring | Viability (30%) + Feasibility (30%) + Desirability (40%) |
| JTBD | Jobs-to-be-Done problem framing |
| Assumption Log | Critical assumptions with kill criteria |

**Output**: Scored Idea Canvas with composite VFD rating

### 2. PM Planner Agent (`pm-planner-agent.md`)
**When to use**: Roadmaps, sprint planning, feature prioritization

| Framework | Purpose |
|-----------|---------|
| RICE Scoring | Data-driven prioritization |
| MoSCoW | Release scoping |
| Effort/Impact Matrix | Quick visual prioritization |

**Output**: Phased roadmap with milestones and success metrics

### 3. PM PRD Writer Agent (`pm-prd-writer-agent.md`)
**When to use**: Formal product documentation

**Output**: Complete PRD with:
- Problem statement with evidence
- Goals and explicit non-goals
- User stories with acceptance criteria
- Non-functional requirements
- Edge cases and error handling
- Release plan with rollback strategy

### 4. PM Researcher Agent (`pm-researcher-agent.md`)
**When to use**: Market sizing, competitive analysis, user research synthesis

| Mode | Output |
|------|--------|
| Market Sizing | TAM/SAM/SOM with assumptions |
| Competitive Analysis | Feature matrix, SWOT, positioning map |
| User Research | Findings with confidence levels |
| Technology Scouting | Build vs. buy recommendation |

### 5. PM Prototype Agent (`pm-prototype-agent.md`)
**When to use**: Visualizing product concepts before development

| Level | Scope |
|-------|-------|
| Sketch Spec | Text-based wireframe descriptions |
| HTML Prototype | Working responsive prototypes |
| Interactive | Full state management and transitions |

### 6. PM Metrics Agent (`pm-metrics-agent.md`)
**When to use**: Defining success metrics, OKRs, experiments

**Output**: North Star metric + input metrics + health guardrails + experiment frameworks

---

## Product Lifecycle Workflow

The `product-lifecycle.md` skill defines the complete pipeline with stage gates:

```
IDEATION ──[VFD ≥ 6]──→ RESEARCH ──[TAM + Competitors]──→ PLANNING
    ↑                                                          │
    │                                                    [RICE + Roadmap]
    │                                                          │
    └──[Kill if unviable]─── METRICS ←── PROTOTYPE ←── PRD DRAFT
                               │
                          [Launch Ready]
                               │
                            SHIPPED
```

### Stage Gates
| Stage | Gate Criteria |
|-------|--------------|
| Ideation → Research | VFD composite ≥ 6/10, riskiest assumption identified |
| Research → Planning | TAM estimated, ≥2 competitors analyzed |
| Planning → PRD | RICE scores assigned, dependencies mapped |
| PRD → Prototype | All user stories have acceptance criteria |
| Prototype → Launch | Happy path walkable, feedback captured |

---

## Quality Standards

The `pm-standards.md` rule enforces:

### Writing Rules
- ✅ Lead with concrete artifacts (numbers, screenshots, metrics)
- ✅ Every claim backed by evidence or labeled as estimate
- ✅ Trade-offs explicit in every recommendation
- ❌ No "game-changer", "revolutionary", "cutting-edge"
- ❌ No unsourced market claims
- ❌ No "simple and intuitive" (unmeasurable)

### Portfolio-Grade Standards (Product Space Aligned)
Every PM artifact must include:
- Real problem statements backed by user research
- Clear metrics with before/after or target/actual
- Evidence of structured thinking (frameworks applied, not just named)
- Trade-off analysis showing why alternatives were rejected
- Impact measurement showing what changed

### Case Study Structure
```
Context → Problem → Process → Solution → Impact → Learnings
```

---

## Example Invocations

```bash
# Brainstorm and score a product idea
"Use the pm-ideation-agent to evaluate an AI-powered review summarizer for e-commerce"

# Run competitive analysis
"Use the pm-researcher-agent to analyze the customer success software market"

# Create a PRD
"Use the pm-prd-writer-agent to write a PRD for a browser extension MVP"

# Plan a sprint
"Use the pm-planner-agent to plan Q3 sprint 1 with 3 engineers"

# Define success metrics
"Use the pm-metrics-agent to create OKRs for the review summarizer launch"
```

---

## Inspired By

- **[everything-claude-code](https://github.com/affaan-m/everything-claude-code)** — The agent harness performance optimization system (179K+ ⭐). This repo adapts ECC's agent/skill/rule architecture for PM-specific workflows.
- **[The Product Space](https://theproductspace.in)** — Portfolio and proof-of-work standards that define what "PM-grade" output looks like.

---

## Contributing

Contributions welcome! Add:
- New PM frameworks as skills
- Industry-specific agent variants (FinTech PM, HealthTech PM)
- Worked examples and case studies
- Integration guides for more AI assistants

---

## License

MIT — Use freely, modify as needed, contribute back if you can.

---

**Star this repo if it helps you ship better products. 🚀**
